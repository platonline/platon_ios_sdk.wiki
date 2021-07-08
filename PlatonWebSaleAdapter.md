
Операция используется для немедленных веб-платежей.  
Результат запроса - URL запрос который содержит ссылку на страницу оплаты
```swift
public func sale(productSales: [PlatonProductSale]? = nil,
                   successUrl: String,
                      orderId: String,
                 payerWebSale: PlatonPayerWebSale? = nil,
                   additional: PlatonWebSaleAdditional,
                   completion: PlatonWebCalback<PlatonResponse<String>> = nil)
```