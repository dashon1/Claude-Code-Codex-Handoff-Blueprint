# Payment Integration Task

**Task Type:** Financial Feature  
**Priority:** Critical  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the payment integration]

## Payment Provider

**Provider:** [Stripe/PayPal/Braintree/Square]
**Mode:** [Test/Live]

## Payment Methods

| Method | Status | Countries |
|--------|--------|-----------|
| Credit Card | [Enabled] | [List] |
| Debit Card | [Enabled] | [List] |
| Bank Transfer | [Enabled] | [List] |
| Digital Wallet | [Enabled] | [List] |

## Integration Flow

### Checkout
1. User selects items
2. Create payment intent/order
3. Display payment form
4. Process payment
5. Handle response

### Webhook Events
| Event | Handler | Description |
|-------|---------|-------------|
| payment_intent.succeeded | [handler] | Payment successful |
| payment_intent.failed | [handler] | Payment failed |
| charge.refunded | [handler] | Refund processed |

## Implementation

```typescript
// Create payment intent
const paymentIntent = await stripe.paymentIntents.create({
  amount: order.total * 100, // cents
  currency: 'usd',
  customer: user.stripeCustomerId,
  metadata: { orderId: order.id }
});

// Handle webhook
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature'],
    process.env.STRIPE_WEBHOOK_SECRET
  );
  
  await handleWebhook(event);
  res.json({ received: true });
});
```

## Security Requirements

- [ ] PCI compliance (use provider's hosted fields)
- [ ] Never store card numbers
- [ ] 3D Secure authentication
- [ ] Fraud detection integration
- [ ] Idempotency keys

---

**Created:** [Date]
**Task ID:** [TASK-PAY-XXXX]