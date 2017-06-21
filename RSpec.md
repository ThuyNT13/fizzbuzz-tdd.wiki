RSpec is a testing framework written in Ruby for testing Ruby code. 

Go to [RSpec - Getting Started](https://relishapp.com/rspec/docs/gettingstarted) for instructions to install RSpec 

Read [An Introduction to RSpec](http://blog.teamtreehouse.com/an-introduction-to-rspec) to get an idea of the syntax to use. Also, utilize [RSpec Matchers](https://relishapp.com/rspec/rspec-expectations/docs/built-in-matchers).

Add a Gemfile to your project repo called `Gemfile`. In the file add this code:

```ruby
source "https://rubygems.org"

gem "rspec"
```

Run this code to fetch the rspec gems and resolve dependencies:

```bash
bundle install
```

Now you should be able to run your test: 

```bash
rspec code_to_test.rb
```

Start with the tests running red and work to solve it, to turn it green. 

## References

* [An Introduction to RSpec](http://blog.teamtreehouse.com/an-introduction-to-rspec)

* [RSpec Documentation](https://relishapp.com/rspec)

* [RSpec Matchers](https://relishapp.com/rspec/rspec-expectations/docs/built-in-matchers)

* [Better Specs](http://www.betterspecs.org) - Best Practices for Writing Specs