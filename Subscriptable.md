This concern generates a new model with the Stripe Subscription behavior, or adds this behavior to an existing model and takes care of customer creation on Stripe.

### Getting Started

First we need to configure our models and then we will need to setup the routes to the model.

#### Create Migration/Model

```sh
bin/rails generate subscriptable ModelName
```

#### Enable Subscriptable

```ruby
class User < ActiveRecord::Base
  subscriptable
end
```

#### Available options

The subscriptable method:
- `delete_customer_on_destroy` default to `false`, destroy the customer on stripe when the model is deleted

#### Available attributes

The subscriptable generator adds the following attribute to your model:
- `stripe_customer_id`

#### How to customize the customer attributes

You can override the following methods in order to customize your Stripe customer attributes:

- `stripe_customer_name` default to `"#{table_name}_#{id}"`
- `stripe_customer_attrs` default to empty hash `{}`

More attributes you can go over: [Stripe Customer Doc](https://stripe.com/docs/api/customers/create?lang=ruby)

#### Available Callbacks

```ruby
before_stripe_customer_creation # Before the customer creation
around_stripe_customer_creation # Around the customer creation
after_stripe_customer_creation # After the customer creation

before_stripe_customer_deletion # Before the customer deletion
around_stripe_customer_deletion # Around the customer deletion
after_stripe_customer_deletion # After the customer deletion
```

#### Available Relationships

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
