Here you will see how to setup routes to products.

#### product_for

`product_for` method for routes. This method is responsible to generate all needed routes for products and prices.

#### Devise integration

`product_for` is build to play with devise. For example, by calling `product_for` with a `devise_for`, it automatically requires authentication. 

**Note:** By now the product routes are only available to play with authentication.

#### Examples

Let's say you have an `User` model configured to use devise authentication 
and you are using our provided product model `Flatirons::Saas::Product`, After creating this inside your routes:

```ruby
devise_for :users
product_for :users
```

This method will create the needed routes:

```
# Flatirons::Saas::Product routes for authenticated resource (default)
GET    /users/products             flatirons/saas/products#index
```

If you are using a custom product model you can use the `productable_class_name` option.

```ruby
devise_for :users
product_for :users, productable_class_name: 'MyAmazingProduct'
```

This method is going to look inside your `MyAmazingProduct` model and create the needed routes:

```
# MyAmazingProduct routes for authenticated resource (default)
GET    /users/products             flatirons/saas/products#index
```

#### Options

You can configure your routes with some options:

- class_name: set up a different class to be looked up by authentication, if it cannot be properly found by the route name.

```ruby
product_for :users, class_name: 'Account'
```

- path: allows you to set up path name that will be used, as rails routes does. 
The following route configuration would set up your route as `/accounts` instead of `/users`:

```ruby
product_for :users, path: 'accounts'
# GET    /accounts/products             flatirons/saas/products#index
```
