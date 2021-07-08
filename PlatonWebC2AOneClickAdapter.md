
Операция позволяет получить преимущество при погашении клиентами кредитных организаций используя пониженный тариф по Дебету. 
Со стороны плательщика проводится упрощенная оплата с вводом только CVV.
В запросе используется ранее сохраненная карта в виде зашифрованого card_token, который можно получить из callback при первой [Дебетовое погашение](https://github.com/platonline/platon_ios_sdk/wiki/PlatonWebC2AAdapter) или [Верификация карты](https://github.com/platonline/platon_ios_sdk/wiki/PlatonWebCardVerificationAdapter). 
Результат запроса - URL запрос который содержит ссылку на страницу оплаты
```swift
public func sale(productSales: PlatonProductSale,
                   successUrl: String,
                      orderId: String,
                 payerWebSale: PlatonPayerWebSale? = nil,
                   additional: PlatonWebSaleAdditional,
                   completion: PlatonWebCalback<PlatonResponse<String>> = nil)
```