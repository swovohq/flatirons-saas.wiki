## Getting Started

Add this line to your application's Gemfile:

```ruby
gem "flatirons-saas"
```

Then run `bundle install`

Now you need to run `rails g flatirons:install`.

- It will copy our required migrations to your migrations folder.
- It will create the initializer `flatirons_saas.rb`.
- It will mount our gem inside your `route.rb`.

You may now continue with:

- [Productable](https://github.com/flatironsdevelopment/flatirons-saas/wiki/Productable) - Product Management
- [Product Routes](https://github.com/flatironsdevelopment/flatirons-saas/wiki/Product-Routes) - Product Routes
- [Subscriptable](https://github.com/flatironsdevelopment/flatirons-saas/wiki/Subscriptable) - Customer Management and Subscription Relationship
- [Subscription](https://github.com/flatironsdevelopment/flatirons-saas/wiki/Subscription) - Subscription Model
- [Subscription Routes](https://github.com/flatironsdevelopment/flatirons-saas/wiki/Subscription-Routes) - Subscription and Payment Method Routes for a subscriptable
- [SoftDeletable](https://github.com/flatironsdevelopment/flatirons-saas/wiki/SoftDeletable) - Soft Deletable Concern