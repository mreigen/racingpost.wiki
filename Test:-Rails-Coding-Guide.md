# Rails Coding Guide

## Rails Best Practices Checklist
These items are collected from rails-bestpractices.com. This page should be amended to fit our team's coding standards.

Check out [http://rails-bestpractices.com](http://rails-bestpractices.com)

GitHub: [http://github.com/railsbp/rails_best_practices](http://github.com/railsbp/rails_best_practices)

#### General
* [Add Db Index](https://rails-bestpractices.com/posts/2010/07/24/always-add-db-index/). For 'high traffic' tables, the foreign keys should be indexed.
* [Use Demeters](https://rails-bestpractices.com/posts/2010/07/24/the-law-of-demeter/)

Instead of
```ruby
post.category.name
post.category.type
```
Use
```ruby
class Post < ActiveRecord::Base
  belongs_to :category
  delegate :name, :type, :to => :user, :prefix => true
end

# now we can use
post.category_name
post.category_type
```
* [Use query attribute](https://rails-bestpractices.com/posts/2010/10/03/use-query-attribute/)

Instead of
```ruby
if !something.blank?
if !something.nil?
```
Use
```ruby
if something.present?
# or
if something?
```

* [Don't rescue Exception](https://rails-bestpractices.com/posts/2012/11/01/don-t-rescue-exception-rescue-standarderror/)
Rescuing `Exception` will also rescue `SyntaxError`, `LoadError`, and `Interrupt`
```ruby
begin
  ...
rescue Exception => e
  ...
end
```
Catch `StandardError` instead:
```ruby
begin
  ...
rescue => e
  ...
end
```

* [Remove trailing whitespace](https://rails-bestpractices.com/posts/2010/12/02/remove-trailing-whitespace/)

#### Views
* [Move code into Controller](https://rails-bestpractices.com/posts/2010/07/24/move-code-into-controller/)
* [Move code into Helper](https://rails-bestpractices.com/posts/2010/07/24/move-code-into-helper/)
* [Move code into Model](https://rails-bestpractices.com/posts/2010/07/24/move-code-into-model/)

#### Models
* [Model logic should stay in Model](https://rails-bestpractices.com/posts/2010/07/21/move-model-logic-into-the-model/)
* [Use Model Association](https://rails-bestpractices.com/posts/2010/07/19/use-model-association/)

#### RESTful Conventions
* [Don't over use route customizations](https://rails-bestpractices.com/posts/2010/07/22/overuse-route-customizations/)
* [Restrict auto-generated routes](https://rails-bestpractices.com/posts/2011/08/19/restrict-auto-generated-routes/)

#### Controllers
* [Simplify render in controllers](https://rails-bestpractices.com/posts/2010/12/12/simplify-render-in-controllers/)

#### Mailer
* [Use Multipart alternative as content_type of emails](https://rails-bestpractices.com/posts/2010/08/05/use-multipart-alternative-as-content_type-of-email/)


## Rails Style Guide
* [Rails Style Guide](https://github.com/bbatsov/rails-style-guide/blob/master/README.md)
* [Ruby Style Guide](https://github.com/bbatsov/ruby-style-guide/blob/master/README.md)


## In general

* ### [Check the return value of '#save', or use '#save!'](https://rails-bestpractices.com/posts/2012/11/02/check-the-return-value-of-save-otherwise-use-save/)

Instead of
```ruby
def
  ...
  post.save
end
```

Since the `post.save` can fail silently, we should use:

```ruby
if post.save
# or
post.save!
```

The same goes for `update_attributes` and `create` (except that `create` does not return a `boolean` value)

* ### Use predicate methods when a conditional statement is getting long

Instead of
```ruby
if post.category.present? && current_user.admin? && can_be_reviewed? && post.type == 'Article'
  # do something
end
```
Do
```ruby
def editable?
  post.category.present? && current_user.admin? && can_be_reviewed? && post.type == 'Article'
end

if post.editable?
  # do something
end
```
Long conditional code can be hard to understand. When being maintained, it can slow down development speed and can be prone to errors especially if the method is not well tested in unit testing.

For example
```ruby
if (user? && user.paid_customer? || user.admin?) && (changes_status && canceled?) || (changes && (changes_due_at || changes_start_at))
  # do something
end
```
Do
```ruby
def changes_look_good? # rename depending on the context, you get the idea
  # can be broken down more depending on the context and logic
  (changes_status && canceled?) || (changes && (changes_due_at || changes_start_at))
end

def user_valid? # depends on the context
  user? && user.paid_customer? || user.admin?
end
# yay, now we can use
if user_valid? && changes_look_good?
  # do something
end
```