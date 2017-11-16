Используется для *RECURRING* как для единой системы сообщений (SMS), так и для системы двойного сообщения (DMS)
Запрос *RECURRING_SALE* имеет такую же логику, как запрос *SALE* (см. [PlatonSaleAdapter](https://github.com/platonline/platon_ios_sdk/wiki/PlatonSaleAdapter)), единственное различие заключается в том, что вам необходимо предоставить первичный идентификатор *TRANSACTION* первичной транзакции в платформе (firstTransId), и этот запрос создаст вторичную транзакцию с ранее использованными данными держателя карты из первичной транзакции

Результат запроса - разные статусы оплаты в зависимости от отправленных параметров:
* **success** - успешный
* **unsuccess** - не успешный
* **recurringInit** - успешный с рекуррентной оплатой
* **secure3d** - успешный с URL-запросом на странице 3D проверки
* **async** - успешный ассинхронный
* **failure** - ошибка процесса оплаты
```swift
public func sale(order: PlatonOrder,
             recurring: PlatonRecurring,
                  hash: String,
                  auth: PlatonOption? = nil,
                 async: PlatonOption? = nil,
            completion: PlatonCalback<PlatonSaleResponse> = nil)
```