This concern takes care of customer creation on Stripe and relates your model with subscriptions.
Additionally takes care to relate your model with stripe payment methods.

Here you can generate a new model with the Stripe subscription behavior or add this behavior to an existing model.

First you need to configure the model and then you will be able to setup the [routes](https://github.com/flatironsdevelopment/flatirons-saas/wiki/Subscriptions-and-Payment-Methods-Routes) to the model.

### Subscriptable Concern

When a subscriptable model was created it also creates the customer on Stripe.

#### Create Migration/Model

```ruby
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

The `subscriptable` generator adds the following attribute to your model:
- `stripe_customer_id`

#### How to customize the customer attributes

You can override the following methods in order to customize your Stripe customer attributes:

- `stripe_customer_name` default to `"#{table_name}_#{id}"`
- `stripe_customer_attrs` default to empty hash `{}`

More attributes you can go over: [Stripe Customer Doc](https://stripe.com/docs/api/customers/create?lang=ruby)

#### Payment Methods
You can attach or retrieve payment methods.

```ruby
user = User.first
payment_method = user.attach_payment_method(payment_method_id, set_as_default: false) # attach a new payment method
payment_methods = user.payment_methods # retrieve all payment methods
```

#### Available Relationships

The `subscriptable` concern adds a has_many subscriptions relationship:

```ruby
User.first.subscriptions # user subscriptions
```

#### Available Callbacks

```ruby
before_stripe_customer_creation # Before the customer creation
around_stripe_customer_creation # Around the customer creation
after_stripe_customer_creation # After the customer creation

before_stripe_customer_deletion # Before the customer deletion
around_stripe_customer_deletion # Around the customer deletion
after_stripe_customer_deletion # After the customer deletion
```