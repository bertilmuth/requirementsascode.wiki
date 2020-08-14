A _model_ contains _use cases_ with _flows_.
A use case is a goal of a user, like "buy product" for the customer of an e-commerce website.
The user can be a human user, or another system or service. The user's role, e.g. customer, is called an _actor_.
The system/service that owns the model itself can also be seen as an actor.

Each flow is a sequence of interactions between the user and the system. With each interaction, the system advances towards the goal,
or deals with errors along the way. Here's an example model created with requirements as code:

``` java
Model model = Model.builder()
  .useCase(useCreditCard) // 1
    .basicFlow() //2
        .step(assigningLimit).user(requestsToAssignLimit).systemPublish(assignedLimit) //3
        .step(withdrawingCard).user(requestsWithdrawingCard).systemPublish(withdrawnCard).reactWhile(accountIsOpen)
        .step(repaying).user(requestsRepay).systemPublish(repay).reactWhile(accountIsOpen)

    .flow("Withdraw again").after(repaying) //2a
        .step(withdrawingCardAgain).user(requestsWithdrawingCard).systemPublish(withdrawnCard)
        .step(repeating).continuesAt(withdrawingCard)

    .flow("Cycle is over").anytime()
        .step(closingCycle).on(requestToCloseCycle).systemPublish(closedCycle)

    .flow("Limit can only be assigned once").condition(limitAlreadyAssigned)
        .step(assigningLimitTwice).user(requestsToAssignLimit).system(throwsAssignLimitException)

    .flow("Too many withdrawals").condition(tooManyWithdrawalsInCycle) 
        .step(withdrawingCardTooOften).user(requestsWithdrawingCard).system(throwsTooManyWithdrawalsException)
.build();
return model;

```
