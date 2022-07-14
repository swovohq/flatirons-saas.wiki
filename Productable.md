This concern takes care of production creation on Stripe. Additionally takes care to relate your model with stripe prices.

By default, we provide a productable model `Flatirons::Saas::Product` you can use it or you can generate your own productable model.

If you'll use our product model you are able to setup the [routes](https://github.com/flatironsdevelopment/flatirons-saas/wiki/Product-Routes) to the model.

### Flatirons::Saas::Product

You can use the `Flatirons::Saas::Product` model to easy going.

This model includes the `productable` concern and has two attributes:

- `name` required, the product name
- `description` optional, the production description

### Produtable Concern

When a productable model was created it also creates the product on Stripe.

#### Available attributes

The productable concern requires/provides the following attributes to your model:

- `name` The product name
- `stripe_product_id` Stripe Product ID

**Note:** The `name` attribute can be optional if you override the `stripe_product_name` method.

#### How to customize the product attributes

You can override the following methods in order to customize your Stripe product attributes:

- `stripe_product_name` default to `:name` attribute
- `stripe_product_attrs` default to empty hash `{}`

More attributes you can go over: [Stripe Customer Doc](https://stripe.com/docs/api/products/create?lang=ruby)

#### Prices
You can create or retrieve prices.

```ruby
# On this example we'll use our Flatirons::Saas::Product model

product = Flatirons::Saas::Product.first
price = product.create_price(unit_amount: 1099, currency: 'usd', recurring_interval: 'month', extra_fields: {}) # create a new price
prices = product.prices # retrieve all prices
```

More attributes you can go over: [Stripe Price Doc](https://stripe.com/docs/api/prices/create?lang=ruby)

### Creating your own productable model

Here you can generate a new model with the Stripe productable behavior or add this behavior to an existing model.

#### Create Migration/Model

```sh
bin/rails generate productable MyProduct
```

#### Enable Productable

```ruby
class MyProduct < ActiveRecord::Base
  productable
end
```

#### Available options

The productable method:
- `delete_product_on_destroy` default to `false`, destroy the product on stripe when the model is deleted

#### Available Callbacks

```ruby
before_stripe_product_creation # Before the product creation
around_stripe_product_creation # Around the product creation
after_stripe_product_creation # After the product creation

before_stripe_product_deletion # Before the product deletion
around_stripe_product_deletion # Around the product deletion
after_stripe_product_deletion # After the product deletion
```