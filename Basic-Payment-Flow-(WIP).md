![Mock BSP one time payment UI-UX flow](https://github.com/bryan-t-burke/mock-Billing-Service-Provider/assets/165207367/84ab4f79-a1c4-4bdc-8e67-2d9b5570acae)

When a user accesses the one time payment flow page, they must provide account information to look up their account. At a minimum an account number must be provided. Based on the merchant and other potential requirements, other datums such as zip code, meter numbers, phone numbers, etc. could be required to look up the account. If an account wasn't found with the provided information, then an error screen prompts the user to change some of their inputs.

Part of the account look up is retrieving the amount due, and for reference the payment date. Depending on the merchant and various other factors, the user may have the option to pay a custom amount instead of the amount due.

After specifying how much they would like to pay, the user enters their payment information in the next page. For now, only credit or debit card payments are accepted.

After entering payment information, the user has the option to review the information before the payment is submitted. If they choose to cancel the payment, then nothing happens and the information entered is not saved anywhere.

Inform the user whether or not the payment was successfully submitted.