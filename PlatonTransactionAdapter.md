Получает статус заказа из платформы платежей

Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **failure** - ошибка процесса оплаты
```swift
public func getTransStatus(transactionId: String,
                              payerEmail: String,
                              cardNumber: String,
                              completion: PlatonCalback<PlatonResponse<PlatonTransactionStatus>> = nil)
```

<br/>

Получает всю историю транзакций по заказу

Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **failure** - ошибка процесса оплаты
```swift
public func getTransDetails(transactionId: String,
                               payerEmail: String,
                               cardNumber: String,
                               completion: PlatonCalback<PlatonResponse<PlatonTransactionDetails>> = nil)
```