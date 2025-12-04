# LearnLynk – Technical Assessment 

## Submission

### Stripe Answer

1. When an application fee payment is initiated by a user, insert a row into payment_requests with the application ID, amount, and status pending.
2. The backend creates a Stripe Checkout session through the Stripe API with amount, currency, success URL, and cancel URL specified.
3. Save the session ID and other metadata, such as user ID or application ID, in the payment_requests row.
4. Return the session ID to the frontend so the user can be redirected to Stripe Checkout.
5. User completes payment on Stripe; Stripe sends a webhook to a backend endpoint.
6. Within your webhook, validate the Event Signature and ensure the payment was successful.
7. Mark the corresponding row in payment_requests as paid or failed depending on the event
8. Upon verification of the payment, move the application stage or timeline to the fee paid status to enable subsequent workflow steps.
