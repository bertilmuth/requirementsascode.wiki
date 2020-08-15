A _model_ can contain _use cases_ with _flows_. A use case represents a goal of a user, like 'buy product'. A flow defines the steps to reach the goal, or handle errors along the way. A user can be a human user, like an e-commerce customer, or a system or service. 

Here's part of an example model created with requirements as code:

``` java
Model model = Model.builder()
  .useCase(useCreditCard)
    .basicFlow()
        .step(assigningLimit).user(requestsToAssignLimit).systemPublish(assignedLimit)
        .step(withdrawingCard).user(requestsWithdrawingCard).systemPublish(withdrawnCard).reactWhile(accountIsOpen)
        .step(repaying).user(requestsRepay).systemPublish(repay).reactWhile(accountIsOpen)

    .flow("Withdraw again").after(repaying)
        .step(withdrawingCardAgain).user(requestsWithdrawingCard).systemPublish(withdrawnCard)
        .step(repeating).continuesAt(withdrawingCard)

    .flow("Too many withdrawals").condition(tooManyWithdrawalsInCycle) 
        .step(withdrawingCardTooOften).user(requestsWithdrawingCard).system(throwsTooManyWithdrawalsException)
.build();
```
As you can see, the use case `useCreditCard `has three flows, one _basic flow_ and two _alternative flows_.
# Flows
A flow is a sequence of steps. The `modelRunner` can only run a step if it has run the step before it in the flow, or if it's the first step of a flow.

A use case has exactly one basic flow. Either you specify it, or requirements as code creates an empty one implicitly.
You should state the 'happy day scenario' in the basic flow: the case where nothing goes wrong, and the user reaches her goal.

The first line of an alternative flow should either contain a _flow position_, e.g. `after(repaying)`, or a _condition_, e.g `condition(tooManyWithdrawalsInCycle)`, or both. Such a flow starts when:
* the runner is at the position defined by the flow position (if present), and
* the condition is fulfilled (if present), and
* the message to react to is an instance of the class defined in the first step of the alternative flow, or the first step defines no message.

IMPORTANT NOTE: if both the flow position and the condition are missing in the first line, it **does not** mean that the flow can start at any time. It means that the flow can only start right at the beginning, after your code called `modelRunner.run()`, when no step has been run. That's the case with the basic flow in the example. If you want to express that a flow can start at any time, use the flow position `anytime()` instead.