
### Subscription
The Subscription model stores all subscriptions created on Stripe and relates it to the subscriptable concern.

```ruby
Flatirons::Saas::Subscription
```

#### Available enums
The subscription model has the following enums:

```ruby
enum status: { active: 'active', cancelled: 'cancelled' }
```

#### Available Validations

The subscription adds the following validations:
- `status, presence: true, inclusion: { in: statuses }`
- `stripe_subscription_id, presence: true, uniqueness: true`

#### Available Relationships

The subscription model belongs to the subscriptable

```ruby
Flatirons::Saas::Subscription.first.subscriptable
```