Используйте этот инициализатор для создания объекта PlatonCredentials и используйте его для инициализации SDK. 
* **clientKey** - Уникальный ключ для идентификации учетной записи в платежной платформе. 
* **clientPass** - Пароль для аутентификации клиента в платежной платформе. 
* **paymentUrl** - URL-адрес для запроса платежной платформы. 
* **termUrl3Ds** - URL-адрес, по которому клиент должен быть возвращен после 3DSecure проверки. Это поле обязательно, если ваша учетная запись поддерживает 3DSecure
````swift
init(clientKey: String, clientPass: String, paymentUrl: String, termUrl3Ds: String? = nil)
````

Пример:
````swift
let credentials = PlatonCredentials(clientKey: client_key,
                                   clientPass: client_pass,
                                   paymentUrl: payment_url,
                                   termUrl3Ds: term_url_3ds)
[PlatonSdk](https://github.com/platonline/platon_ios_sdk/wiki/PlatonSDK).config(credendials: credentials)
````