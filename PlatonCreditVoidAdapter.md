Запрос используется для выполнения транзакций **Refund** и **Reversal**
* **Reversal** - транзакция используется для отмены удержания средств на карточном счете, ранее разрешенных транзакцией **Auth**
* **Refund** - транзакция используется для возврата средств на карточный счет, ранее представленный транзакциями **Sale** или **Capture**

Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **failure** - ошибка процесса оплаты
```swift
public func creditVoid(transactionId: String,
                          payerEmail: String,
                          cardNumber: String,
                              amount: Float? = nil,
                          completion: PlatonCalback<PlatonResponse<PlatonCreditVoid>> = nil)
```