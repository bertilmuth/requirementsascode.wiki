A _model_ can contain _use cases_ with _flows_. A use case represents a goal of a user, like 'buy product'. A flow defines the steps needed to reach the goal, or handle errors along the way. A user can be a human user, like a retail customer, or a system/service. 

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
As you can see, the use case `useCreditCard `has three flows, one _basic flow_ and two alternative flows.
# Flows
A flow is a sequence of steps. The `ModelRunner `can only run a step if the step before it has completed, or if it's the first step of the flow.

A use case has exactly one basic flow. Either you define it, or requirements as code generates an empty one implicitly.
The basic flow should define the 'happy day scenario': nothing goes wrong, the user reaches her goal.

In the example, it's the normal usage of a credit card: after a credit limit has been assigned, the user can withdraw and repay money.

A flow can optionally have a flow position, e.g. `after(repaying)`, or a condition, e.g `condition(tooManyWithdrawalsInCycle)`.

If a flow has neither of both, like the basic flow in the example, it means: the flow can only start at the beginning, i.e. after your code called modelRunner.run(), or when the runner continues at the first step of the flow later on.
