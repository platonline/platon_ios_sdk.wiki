####  Class which holds all Platon credentials which was passed from **PlatonSdk.config(...)** methods
````swift
public let clientKey: String // Unique key to identify the account in Payment Platform (used as request parameter)
public let clientPass: String // Password for Client authentication in Payment Platform (used for calculating hash parameter)
public let paymentUrl: String // URL to request the Payment Platform
public let termUrl3Ds: String? // URL to which Customer should be returned after 3D-Secure. This field is (Required) when your account support 3DSecure (string up to 1024 symbols)
````

Provide Platon SDK credentials and store them here
````swift
init(clientKey: String, clientPass: String, paymentUrl: String, termUrl3Ds: String? = nil)
````