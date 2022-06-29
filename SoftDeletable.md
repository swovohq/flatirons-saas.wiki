### Create Migration

```sh
bin/rails generate migration AddDeletedAtToUsers deleted_at:datetime:index
```

### Enable SoftDeletable

```ruby
class User < ActiveRecord::Base
  soft_deletable
end
```

### Available Scopes

SoftDeletable provides the following scopes:

```ruby
default_scope { where(deleted_at: nil) }
scope :only_deleted, -> { unscope(where: :deleted_at).where.not(deleted_at: nil) }
scope :with_deleted, -> { unscope(where: :deleted_at) }
```

If a record is delete, it won't be retrieved when accessing the database.

So, `User.all` will not include the deleted records.

When you want to access them, you have 2 options:

```ruby
User.only_deleted # retrieves only the deleted records
User.with_deleted # retrieves all records, deleted or not
```

### Available Methods

```ruby
user = User.first
user.soft_destroy # soft delete the record
user.soft_restore # restore the deleted record
```

All associations marked as `dependent: :destroy` are also recursively destroyed/recovered.

If you would like to disable this behavior, you can call soft_destroy/soft_recover with the recursive option:

```ruby
user = User.first
user.soft_destroy(recursive: false)
user.soft_recovery(recursive: false)
```

### Available Callbacks

```ruby
before_soft_restore :my_before_soft_restore
around_soft_restore :my_around_soft_restore
after_soft_restore :my_after_soft_restore

before_soft_destroy :my_before_soft_destroy
around_soft_destroy :my_around_soft_destroy
after_soft_destroy :my_after_soft_destroy
```