````swift
public let clientKey: String // Уникальный ключ для идентификации учетной записи в платежной платформе
public let clientPass: String // Пароль для аутентификации клиента в платежной платформе
public let paymentUrl: String // URL-адрес для запроса платежной платформы
public let termUrl3Ds: String? // URL-адрес, по которому клиент должен быть возвращен после 3DSecure проверки. Это поле обязательно, если ваша учетная запись поддерживает 3DSecure
````

Используйте этот инициализатор для создания объекта PlatonCredentials и используйте его для инициализации SDK
````swift
init(clientKey: String, clientPass: String, paymentUrl: String, termUrl3Ds: String? = nil)
````

Пример:
````swift
let credentials = PlatonCredentials(clientKey: client_key,
                                   clientPass: client_pass,
                                   paymentUrl: payment_url,
                                   termUrl3Ds: term_url_3ds)
PlatonSdk.config(credendials: credentials)
````