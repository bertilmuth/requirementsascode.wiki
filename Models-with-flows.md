A _model_ can contain _use cases_ with _flows_.
A use case is a goal of a user, like "buy product" for the customer of an e-commerce website.  

The user can be a human user, or another system or service. The user's role, e.g. customer, is called an _actor_.
The system/service that owns the model is also an actor.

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

# Flows
A flow is a sequence of interactions between the user and the system. With each interaction, the system advances towards the use case goal. Or it deals with errors along the way. 
A use case has exactly one Basic Flow. Either you define it, or requirements as code generates one implicitly.
