Если учетная запись клиента поддерживает повторяющиеся операции, клиенту будет предоставлена специальная переменная RECURRING_URL, на которою должен быть отправлен запрос POST со специальными параметрами для получения прямых периодических платежей.

Результат запроса - URL запрос который содержит ссылку на страницу платежа

```swift
public func recurringSale(productRecurring: PlatonProductRecurring,
                                 recurring: PlatonRecurringWeb,
                                additional: PlatonWebAdditional? = nil,
                                completion: PlatonWebCalback<PlatonResponse<String>> = nil)
)
```