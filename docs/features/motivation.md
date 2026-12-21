# Motivation

You might wonder what's the USP for this package. Messages (event) queues are usually async and use a broker, etc.

The main goal is to provide a way to separate your domains in Django and reduce coupling between domains or Django apps.

So why should you use "django-queuebie"?

* Thinking in commands and events splits up your business logic from one big chunk to manageable sizes
* Handlers are function-based with a defined input (the context), they are predictable and easy to test
* Decoupling different parts of your application by listening to events instead of imperative programming
* Avoid putting business logic in your view layer since it has to live inside a handler function
* Creates an explicit pattern for connecting services (places of different business logic) instead of chaining them
  individually

# Why not Django signals?

The reader might think "Hey, sync queues in Django? I already have this!" — and that's true, somehow.

The key differences are mostly on a semantic level.

First, commands and events are a concept that doesn't exist for Django signals. They provide a proven way of separating
your business logic, and in addition, provide a basis for discussion with non-technical folks.

Furthermore, queuebie messages (commands and events) don't belong to a model. Models represent the way you store your
data. That's not necessarily the best way to structure your custom logic. So by using signals, you're strongly primed to
think in models, meaning database structure, and not in domain concerns.

Messages provide an explicit context via a dataclass which can be interpreted as an explicit internal API to communicate
between your domains. That's a huge plus since explicit is better than implicit.

Beyond semantics, there are a few technical differences which matter once your flows grow.

## Processing order: breadth instead of depth

Queuebie processes messages as a queue. A handler doesn't trigger the next step itself, it returns the follow-up
messages, and these are appended to the end of the queue. So all handlers of the current message run first, then the
messages they produced, in the order they were produced.

Django signals fire recursively. If a receiver of `post_save` saves another model, that model's receivers run right
away, before the next receiver of the original signal gets its turn. The execution order depends on how deep the
nesting goes and in which order the receivers were connected.

For a straight line of steps, this makes no difference. For a flow which fans out - one command leads to several events,
each of them leading to further commands - breadth-first processing keeps the order predictable and readable.

## Commands have an owner

Signals are pure publish-subscribe: anyone can connect a receiver to any signal, from anywhere in the code base.

Queuebie distinguishes between the two cases. Events are publish-subscribe on purpose: any domain may react to them.
Commands express an intent and belong to their domain. In strict mode, a command can only be handled by a handler of
the same scope (see [QUEUEBIE_STRICT_MODE](settings.md#queuebie_strict_mode)), so another app can't hook into it
unnoticed.

## Handlers return messages

A queuebie handler returns the messages which should happen next. This keeps a flow visible in the code: you can read
in the handler what it leads to, and test that without running the rest of the chain.

Signal receivers can return values as well, but `Signal.send()` just hands them back to the sender as a list of
`(receiver, response)` tuples. Nothing processes them further, so a chain of signals always means that receivers send
the next signal themselves.

## Failure handling

`handle_message()` processes the whole chain inside a single `transaction.atomic()` block on the default database. If
any handler raises an exception, every change the chain made there is rolled back and the exception reaches the caller.
Writes to other database aliases need a transaction of their own.

With signals, it depends on the caller. `Signal.send()` stops at the first failing receiver, so the remaining receivers
don't run, while the change which sent the signal may already be written, unless the caller wrapped it in a transaction
itself. `Signal.send_robust()` catches the exceptions and returns them in the response list. That's fine for optional
notifications, but dangerous for business logic which has to succeed or roll back as a whole: if nobody inspects the
responses, errors are swallowed silently.

## "But that's a hidden dependency!"

A common objection to signals - and to event-driven code in general - is that it hides what happens: you call `save()`,
and somewhere else in the code base something reacts to it, without any hint at the call site.

Queuebie addresses this with explicit contracts:

* Every message is a dataclass of its own, so you find all places that send or handle it by searching for its name
* Handlers live in a fixed place (`handlers/commands/` and `handlers/events/`) and are registered via decorators
* Commands can only be handled within their own scope (in strict mode)
* The registry knows every message and its handlers, so the connections are not scattered across `ready()` methods

The indirection doesn't go away - that's the whole point of decoupling - but it becomes something you can look up.

## A real-world example

A typical bug in signal-based code: a `post_save` receiver enqueues a Celery task, without wrapping it in
`transaction.on_commit()`. The worker picks up the task before the transaction is committed and either doesn't find the
new object or works on data which is rolled back a moment later. The developer calling `save()` can't see that a task is
enqueued at all, so nobody thinks about `on_commit()` at that place.

Queuebie doesn't magically solve this, a handler enqueuing a task needs `on_commit()` just as well. But the side effect
lives in a handler for an explicitly named event, so it is visible where the flow is defined, and you know that the
whole chain runs inside one transaction.

## When not to use queuebie

If a view calls two or three functions one after another, a plain helper function is the better choice. It is easier to
read and to debug than any message-based indirection. Queuebie pays off once your flows branch out: several domains
reacting to the same event, follow-up commands, and fan-out graphs you want to keep readable and testable.

## Different tools for different jobs

Signals are for notifications across boundaries, to code you don't own - that's why Django and third-party packages use
them to let you hook into their internals. Queuebie is for deliberately decoupled flows within your own domain, with
explicit contracts.
