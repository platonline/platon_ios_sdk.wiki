Запрос используется для выполнения обеих транзакций *REFUND* и *REVERSAL*  
* **REVERSAL** - используется для отмены удержания средств на карточном счете, ранее разрешенных транзакцией *AUTH*
* **REFUND** - используется для возврата средств на карточный счет, ранее представленный транзакциями *SALE* или *CAPTURE*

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