
Операция используется для:
Подтверждения личности владельца карты.
Получения токенов rc_token и card_token для последующих выплат и списаний.
Результат запроса - URL запрос который содержит ссылку на страницу оплаты
```swift
 public func verify(productSales: [PlatonProductSale]? = nil,
                       successUrl: String,
                       orderId: String,
                       req_token: String,
                       payerWebSale: PlatonPayerWebSale? = nil,
                       additional: PlatonWebSaleAdditional,
                       verificationAdditional: PlatonWebVerificationAdditional,
                       completion: PlatonWebCalback<PlatonResponse<String>> = nil)
```