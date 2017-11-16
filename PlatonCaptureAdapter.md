Система двойных сообщений (DMS) - DMS представлена транзакциями *AUTH* и *CAPTURE*.  
Используется для отправки ранее разрешенной транзакции(созданной с помощью запроса *AUTH*).  
Удержание средств будет переведено на счет мерчанта.

Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **unsuccess** - не успешный
* **failure** - ошибка процесса оплаты
```swift
public func capture(transactionId: String,
                       payerEmail: String,
                       cardNumber: String,
                           amount: Float? = nil,
                       completion: PlatonCalback<PlatonCaptureResponse> = nil)
```