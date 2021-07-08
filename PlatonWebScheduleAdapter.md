Периодические платежи по расписанию позволяют регулярно осуществлять платежи с сохраненными данными держателей карт.  
Результат запроса - URL запрос который содержит ссылку на страницу платежа
```swift
public func schedule(product: PlatonProduct,
                   recurring: PlatonRecurringWeb,
                  additional: PlatonWebScheduleAdditonal,
                  completion: PlatonWebCalback = PlatonWebCalback<PlatonResponse<String>> = nil)
```


Чтобы удалить существующее повторяющееся расписание, отправьте запрос POST с указанными ниже параметрами.  
Результат запроса - URL запрос который содержит ссылку на страницу платежа
```swift
public func deschedule(recurring: PlatonRecurringWeb,
                      completion: PlatonWebCalback<PlatonResponse<String>> = nil)
```