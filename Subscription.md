The `Subscription` model stores all subscriptions created on Stripe and relates them to the `subscriptable` concern.
When a subscription is created/update it also perform the same action on Stripe.

```ruby
Flatirons::Saas::Subscription
```

#### Available enum fields
The subscription model has the following enum fields:

```ruby
enum status: { active: 'active', cancelled: 'cancelled' }
```

#### Available Validations

The subscription model has the following validations by default:
```ruby 
status, presence: true, inclusion: { in: statuses }
stripe_price_id, presence: true
```

#### Available Relationships

The subscription model belongs to a `subscriptable`

```ruby
# subscription.rb
belongs_to :subscriptable, polymorphic: true
```

The subscription model belongs to a `product`

```ruby
# subscription.rb
belongs_to :product, polymorphic: true
```