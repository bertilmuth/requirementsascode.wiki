A _model_ can contain _use cases_ with _flows_. A use case represents a goal of a user, like 'buy product'. A flow defines the steps to reach the goal, or to handle errors along the way. A user can be a human user, like an e-commerce customer, or a system or service. 

Here's part of an example model created with requirements as code:

``` java
Model model = Model.builder()
  .useCase(useCreditCard)
    .basicFlow()
        .step(assigningLimit).user(RequestToAssignLimit.class).systemPublish(assignedLimit)
        .step(withdrawing).user(RequestToWithdrawMoney.class).systemPublish(moneyWithdrawn).reactWhile(accountIsOpen)
        .step(repaying).user(RequestRepay.class).systemPublish(moneyRepayed).reactWhile(accountIsOpen)

    .flow("Withdraw again").after(repaying)
        .step(withdrawingAgain).user(RequestToWithdrawMoney.class).systemPublish(moneyWithdrawn)
        .step(repeating).continuesAt(withdrawing)

    .flow("Too many withdrawals").condition(tooManyWithdrawalsInCycle) 
        .step(withdrawingTooOften).user(RequestToWithdrawMoney.class).system(throwsTooManyWithdrawalsException)
.build();
```
As you can see, the use case `useCreditCard `has three flows, one _basic flow_ and two _alternative flows_.
# Flows
A flow is a sequence of steps. A _model runner_ can only run a step if it has run the step before it in the flow, or if it's the first step of a flow. There are two ways the model runner progresses in a flow:

1. A step reacts to a message if the message is an instance of the class specified in the step. 

For example, if your code calls `modelRunner().run(model).reactTo(new RequestToAssignLimit(...));` on the above model, the `modelRunner` runs the `assigningLimit` step. After that, the runner is ready to run the `withdrawing `step.

2. If the step doesn't specify a message class, the `modelRunner` runs it automatically. 

For example, the step `step(repeating).continuesAt(withdrawing)` doesn't specify a message class, so the runner runs it automatically after step `withdrawingAgain`.

***

A use case has exactly one basic flow. Either you specify it, or requirements as code creates an empty one implicitly.
You should state the 'happy day scenario' in the basic flow: the case where nothing goes wrong, and the user reaches her goal.

The first line of an alternative flow should either contain a _flow position_, e.g. `after(repaying)`, or a _condition_, e.g `condition(tooManyWithdrawalsInCycle)`, or both. Such a flow starts when:
* the runner is at the position defined by the flow position (if present), and
* the condition is fulfilled (if present), and
* the message to react to is an instance of the class defined in the first step of the alternative flow (or the first step defines no message). 

IMPORTANT NOTE: if there's neither a flow position, nor a condition in the first line, it **does not** mean that the flow can start at any time. It means that the flow can only start right at the beginning, after your code called `modelRunner.run()`, when no step has been run. That's the case with the basic flow in the example. If you want to express that a flow can start at any time, use the flow position `anytime()` instead.

Let's look at these two example flows:
``` java
    .basicFlow()
        .step(assigningLimit).user(RequestToAssignLimit.class).systemPublish(assignedLimit)
        .step(withdrawing).user(RequestToWithdrawMoney.class).systemPublish(moneyWithdrawn).reactWhile(accountIsOpen)
        .step(repaying).user(RequestRepay.class).systemPublish(moneyRepayed).reactWhile(accountIsOpen)

    .flow("Withdraw again").after(repaying)
        .step(withdrawingAgain).user(RequestToWithdrawMoney.class).systemPublish(moneyWithdrawn)
        .step(repeating).continuesAt(withdrawing)
```

What happens when your code makes the following calls?
``` java
...
ModelRunner modelRunner = new ModelRunner().run(model);
modelRunner.reactTo(new RequestToAssignLimit(...));
modelRunner.reactTo(new RequestToWithdrawMoney(...));
modelRunner.reactTo(new RequestRepay(...));
```

Right, the `modelRunner` runs through the basic flow.
But what happens when you send another request to withdraw money after that?
``` java
modelRunner.reactTo(new RequestToWithdrawMoney());
```
The model runner enters the alternative flow, since both the flow position matches, and the first step specifies RequestToWithdrawMoney as a class:
``` java
.flow("Withdraw again").after(repaying)
  .step(withdrawingAgain).user(RequestToWithdrawMoney.class).systemPublish(moneyWithdrawn)
```