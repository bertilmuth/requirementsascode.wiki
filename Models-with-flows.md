A _model_ can contain _use cases_ with _flows_. A use case is a goal of a user, like 'buy product'. A flow defines the steps needed to reach the goal, or handle errors along the way. A user can be a human user, like a retail customer, or a system/service. 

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
A flow is a sequence of steps. The `ModelRunner `can run a step if the step before it has completed.

between the user and the system. With each interaction, the system advances towards the use case goal. Or it deals with errors along the way. 

A use case has exactly one Basic Flow. Either you define it, or requirements as code generates one implicitly.
