Welcome to the api_documentation_sample wiki!
This is a sample api document for training purpose.

# Stripe
## Introduction 
  -> What is Stripe?
  -> What is the API all about
  -> Who is the target audience

## How to connect to the Stripe API
  Visit the base URL. Register with a valid email ID to get full access

## How to Authenticate Stripe API
   The Stripe API uses [API keys](https://docs.stripe.com/keys) to authenticate requests. You can view and manage your API keys in [the Stripe Dashboard](https://dashboard.stripe.com/login?redirect=/apikeys).

Test mode secret keys have the prefix sk_test_ and live mode secret keys have the prefix sk_live_. Alternatively, you can use [restricted API keys](https://docs.stripe.com/keys#limit-access) for granular permissions.


Your API keys carry many privileges, so be sure to keep them secure! Do not share your secret API keys in publicly accessible areas such as GitHub, client-side code, and so forth.

## What are Request and Responses of Stripe API
### What are Request

### What responses can be expected

## Functionality
### What can you do with Stripe API

## Balance
use balance request to find the amount available in your account

`GET `operation is only possible for this request!
End point for this operation:

`{{baseUrl}}/v1/balance`

### Responses

Responses will return standard code:

Response Code: `200 OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ],
        "pending": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ]
    }
}`


### Parameters