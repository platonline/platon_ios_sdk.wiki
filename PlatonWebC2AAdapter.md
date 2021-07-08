
Операция позволяет получить преимущество при погашении клиентами кредитных организаций используя пониженный тариф по Дебету.
Cо стороны плательщика проводится обычная оплата с вводом всех карточных данных.  
Результат запроса - URL запрос который содержит ссылку на страницу оплаты
```swift
public func sale(productSales: PlatonProductSale,
                   successUrl: String,
                      orderId: String,
                 payerWebSale: PlatonPayerWebSale? = nil,
                   additional: PlatonWebSaleAdditional,
                   completion: PlatonWebCalback<PlatonResponse<String>> = nil)
```