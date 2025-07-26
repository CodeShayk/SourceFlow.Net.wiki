## Aggregate Definition
To define a root aggregate you need to derive from `Aggrgate<TEntity>` base class. The `TEntity` is the root entity that is represented by the Aggregate.
Example: Suppose when we need to define a root aggregate that can encapsulate the business functions or behaviour applicable to a bank account entity. Then we first need to define the `BankAccount` entity that represents the domain object that stores the state of the account. To define an Entity we need to derive from `IEntity` interface.
```
 public class BankAccount : IEntity
 {
     public int Id { get; set; }
     public DateTime CreatedOn { get; set; } = DateTime.UtcNow;
     public string AccountName { get; set; } = string.Empty;
     public decimal Balance { get; set; }
     public bool IsClosed { get; set; }
     public string ClosureReason { get; internal set; }
     public DateTime ActiveOn { get; internal set; }
 }
```
Once you define the root entity, you can proceed to implement the Aggregate class to define the business operation that could change the state of the aggregate entity.
To define the Bank Acount root aggregate. You need to implement from `Aggregate<BankAccount` base class.
```
    public class AccountAggregate : Aggregate<BankAccount>
    {
        public void CreateAccount(int accountId, string holder, decimal amount)
        {
            Send(new CreateAccount(new Payload
            {
                Id = accountId,
                AccountName = holder,
                InitialAmount = amount
            }));
        }

        public void Deposit(int accountId, decimal amount)
        {
            Send(new DepositMoney(new TransactPayload
            {
                Id = accountId,
                Amount = amount,
                Type = TransactionType.Deposit
            }));
        }

        public void Withdraw(int accountId, decimal amount)
        {
            Send(new WithdrawMoney(new TransactPayload
            {
                Id = accountId,
                Amount = amount,
                Type = TransactionType.Withdrawal
            }));
        }

        public void Close(int accountId, string reason)
        {
            Send(new CloseAccount(new ClosurePayload
            {
                Id = accountId,
                ClosureReason = reason
            }));
        }
    }
}
```











