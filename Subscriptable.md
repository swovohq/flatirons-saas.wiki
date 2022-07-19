This concern handles customer creation on Stripe and relates your model with subscriptions.
It additionally relates your model with stripe payment methods.

Here you can generate a new model with the Stripe subscription behavior or add this behavior to an existing model.

First you need to configure the model and then you will be able to setup needed [routes](https://github.com/flatironsdevelopment/flatirons-saas/wiki/Subscriptions-and-Payment-Methods-Routes).

### Subscriptable Concern

When a subscriptable model is created, it also creates the customer on Stripe.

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

- `delete_customer_on_destroy` defaults to `false`, destroy the customer on Stripe when the model is deleted

```ruby
class User < ActiveRecord::Base
  subscriptable delete_customer_on_destroy: true
end
```

#### Available attributes

The `subscriptable` generator adds the following attributes to your model:
- `stripe_customer_id`
- `name` you can customize the customer name using the `stripe_customer_name` method.

#### How to customize the customer attributes

You can override the following methods in order to customize your Stripe customer attributes:

- `stripe_customer_name` defaults to `:name`
- `stripe_customer_attrs` defaults to empty hash `{}`

```ruby
class User < ActiveRecord::Base
  subscriptable

  def stripe_customer_name
    first_name
  end

  def stripe_customer_attrs
    { email: email, phone: phone }
  end
end
```

More attributes you can go over: [Stripe Customer Doc](https://stripe.com/docs/api/customers/create?lang=ruby)

#### Payment Methods
You can attach or retrieve payment methods:

```ruby
user = User.first
payment_method = user.attach_payment_method(payment_method_id, set_as_default: false) # attach a new payment method
payment_methods = user.payment_methods # retrieve all payment methods
```

#### Available Relationships

The `subscriptable` concern adds a has_many relationship with `subscriptions`:

```ruby
has_many :subscriptions, class_name: 'Flatirons::Saas::Subscription', as: :subscriptable, dependent: :destroy
```

#### Available Callbacks

```ruby
before_stripe_customer_creation # Before customer creation
around_stripe_customer_creation # Around customer creation
after_stripe_customer_creation # After customer creation

before_stripe_customer_deletion # Before customer deletion
around_stripe_customer_deletion # Around customer deletion
after_stripe_customer_deletion # After customer deletion
```