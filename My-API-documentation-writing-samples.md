This is the technical writing portfolio of Adeline Poumaroux. My portfolio is always a work in progress as I continue to hone my skills.

# Stripe API documentation samples

## Introduction
-> What is Stripe; What's this API about; Use this API for... finance management of online stores...
## Connect to the Stripe API
To connect to the Stripe API:
* Use the https://api.stripe.com base url.
* Sign in or create an account on stripe.com to get full access.

## Authenticate to the Stripe API
To obtain your API key:
1. From your Stripe dashboard, go to [Developers > API keys](https://dashboard.stripe.com/apikeys).
2. In the Standard keys section, click the Secret key token to copy it.
3. Save your API key somewhere safe, where only you can access it.
go there, do that, obtain API key
types of authentication supported: bearer token, ...
give an example how it may look like.

## Requests and responses
What are the requests you can use,
what can you expect as a response: 200 OK, 400 Bad Request

## Functionality
What you can do with the Stripe API

As a developer using the Stripe API, you can:
* Check the balance on a credit card
* ...
### Balance
To retrieve the balance available on a Stripe account, you need to call `{{baseUrl}}/v1/balance` using the method `GET`.

#### Responses
Responses will return standard codes.

Responde code `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ]
}`


#### Parameters

`parameter1` - this is when you should use it; type; optional/mandatory; do we have prefixed values; example