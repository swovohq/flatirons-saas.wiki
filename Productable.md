This concern generates a new model with the Stripe Product behavior, or adds this behavior to an existing model.  

### Create Migration/Model

```sh
bin/rails generate productable ModelName
```

### Enable Productable

```ruby
class Product < ActiveRecord::Base
  productable
end
```

### Available Validations

The productable concern adds the following validations (required by the Stripe API):
- name

