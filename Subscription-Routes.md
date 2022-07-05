Here you will see how to setup CRUD routes to subscriptions.

#### subscription_for

`subscription_for` method for routes. This method is responsible to generate all needed routes for subscription.

#### Devise integration

`subscription_for` is build to play with devise. For example, by calling `subscription_for` with a `devise_for`, it automatically nests your subscriptions with the authenticated resource. 

**Note:** By now the subscription routes are only available to play with current authenticated resource.

#### Examples

Let's say you have an `User` model configured to use `subscriptable`, After creating this inside your routes:

```ruby
devise_for :users
subscription_for :users
```

This method is going to look inside your `User` model and create the needed routes:

```ruby
# Subscription routes for authenticated resource (default)
user_subscriptions GET    /users/subscriptions             {controller:"flatirons/saas/subscriptions", action:"index"}
user_subscriptions GET    /users/subscriptions/:id         {controller:"flatirons/saas/subscriptions", action:"show"}
user_subscriptions POST   /users/subscriptions             {controller:"flatirons/saas/subscriptions", action:"create"}
user_subscriptions PUT    /users/subscriptions/:id         {controller:"flatirons/saas/subscriptions", action:"update"}
```

#### Options

You can configure your routes with some options:

- class_name: set up a different class to be looked up by subscription, if it cannot be properly found by the route name.

```ruby
subscription_for :users, class_name: 'Account'
```

- path: allows you to set up path name that will be used, as rails routes does. 
The following route configuration would set up your route as `/accounts` instead of `/users`:

```ruby
subscription_for :users, path: 'accounts'
```