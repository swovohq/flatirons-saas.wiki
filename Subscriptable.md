This concern generates a new model with the Stripe Subscription behavior, or adds this behavior to an existing model.  

### Create Migration/Model

```sh
bin/rails generate flatirons:saas:subscriptable ModelName
```

### Enable Subscriptable

```ruby
class User < ActiveRecord::Base
  subscriptable
end
```

### Available attributes

The subscriptable concern adds the following attribute to your model:
- `, presence: true, uniqueness: true`

### Available Relationships

The subscriptable concern adds a has_many subscriptions relationship:

```ruby
User.first.subscriptions # user subscriptions
```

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
