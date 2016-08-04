We're available on Maven!
# Adding our Maven Dependency
Add this dependency to your list of dependencies in your `pom.xml`:

    <dependency>
        <groupId>com.redshepherd</groupId>
        <artifactId>RedPay</artifactId>
        <version>1.0.0.dev1</version>
    </dependency>

# Running Charges
First make a config object with your app name, API key, and API endpoint.

    Config config = new Config("DEMO", "vZ9cvj3lONTEGWmuzTJ9tdjmDoEUEb7dPkdMdXyP1/4=","https://redpaydemo.azurewebsites.net/card");

Config objects are passed in as parameters to ChargeBuilder objects.

    ChargeBuilder chargeBuilder = new ChargeBuilder(config)
                    .account("4111111111111111")
                    .cardHolderName("John Doe")
                    .amount(500)
                    .avsZip("60603")
                    .expDate("072018")
                    .cvv("123");

To process a charge, call its `create()` method. It returns a `RedPayResponse` object so be prepared to store it.

    RedPayResponse chargeResponse = chargeBuilder.create();

To check for a successful transaction, call its `getResponseCode()` method. It should return `A` for approved transactions. The `getText()` method provides additional details about the response code if desired.

    if (chargeResponse.getResponseCode().equals("A")) {
        // Approved transaction
    } else {
        // Transaction failed to be processed
    }