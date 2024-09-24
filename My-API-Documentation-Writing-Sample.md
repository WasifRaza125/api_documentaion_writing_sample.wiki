This is the technical writing portfolio of Wasif Raza.

# Sample Stripe API Documentation

## Introduction
-> What is Stripe? What is this API all about? Use this API for ..... Financial Management of API stores....

## How to connect to the Stripe API
-> To connect to the Stripe API, you need to use the https://api.stripe.com base URL. 
-> To be able to get full access, you need to register for an account on Stripe. 

## How to authenticate to the Stripe API
-> Go there.... do that..... obtain the API key
-> Stripe API supports the following type of authentication:
bearer token....
give an example how they may look like...

## Request and Responses of Stripe API
What are the request you can use
What you can expect as a response

## Functionality
What can one do using this particular API? 
As a developer using a stripe API, you can:
- Check a balance on credit cards

### Balance
You can use the balance request to find out the available amount on the credit card. 

`GET` Operation is possible only for this request. End-point for this operation: 

`{{baseUrl}}/v1/balance`

#### Responses

Response code `200: OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "gbp",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "gbp",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`

#### Parameters
parameter1 - this is when you should use it; type (integer etc); optional/mandatory; do we have prefixed values; enter an example
