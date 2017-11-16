Регистрирует расписание для регулярных вторичных транзакций *SALE*  
Сделки создаются платежной платформой на основе данных, взятых из первичной транзакции

Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **failure** - ошибка процесса оплаты
```swift
public func schedule(order: PlatonOrder,
                 recurring: PlatonRecurring,
                periodDays: Int,
                payerEmail: String,
                cardNumber: String,
         scheduleAdditonal: PlatonScheduleAdditonal? = nil,
                completion: PlatonCalback<PlatonResponse<PlatonBasePayment>> = nil)
```
<br/>
Отсроченный платеж для транзакции
Сделки создаются платежной платформой на основе данных, взятых из первичной транзакции

Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **failure** - ошибка процесса оплаты
```swift
public func deschedule(recurring: PlatonRecurring,
                      payerEmail: String,
                      cardNumber: String,
                      completion: ((_ result: PlatonResponse<PlatonBasePayment>) -> Swift.Void)? = nil)
```