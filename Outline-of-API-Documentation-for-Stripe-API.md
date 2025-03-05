# Introduction
* What is Stripe
* Describe the API, i.e., what type of API (REST, JSON, whatever)
* What is the purpose of the API (financial management of online payments)

# How to Connect to Stripe API
* Create an account with [Stripe](https://stripe.com/).
* Use the base URL https://api.stripe.com to connect to the Stripe API. 

# How to Authenticate to the Stripe API 
* List the types of authentications that are supported.
* Include the type of information needed for each type, where to get the info, and examples.

# Functionality
* Functionality corresponds to the [Core Resources](https://docs.stripe.com/api/balance?lang=node) in the Stripe API doc. 
* Explain what can be accomplished with API, how the developer can use the API.
> [!NOTE]
> Depending on the format of the API documentation, this type of info would probably be incorporated with the Requests and Responses info instead of in its own section.

# Requests and Responses of the Stripe API
What requests are available and what are the expected responses.

## Balance

Operation: `GET`

End Point: {{baseUrl}}/v1/balance

Parameters:
> [!NOTE]
> Because balance does not have key-value pairs, the info below (from List all balance transactions) is only an example. 

| Key | Value | Description |
| -------- | -------- | -------- |
| limit | integer | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10.|
| payout | string | For automatic Stripe payouts only, only returns transactions that were paid out on the specified payout ID. |


Response Codes:

`200 OK`

```
{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}
```
`400 Bad Request`

```
{
    "error": {
        "message": "This property cannot be expanded (4).",
        "request_log_url": "https://dashboard.stripe.com/test/logs/req_suKqAjVijDnP6X?t=1741206980",
        "type": "invalid_request_error"
    }
}
```
