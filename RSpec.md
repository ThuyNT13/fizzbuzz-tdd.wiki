RSpec is a testing framework written in Ruby for testing Ruby code. *Minitest* is another testing framework/library for Ruby but it's generally packaged with Rails and since we are just using basic Ruby, RSpec is good enough.

From the command line, check to make sure you have RSpec installed 

```bash
rspec -v
```

If you don't get back an RSpec version number, you will need to install RSpec. Go to [RSpec - Getting Started](https://relishapp.com/rspec/docs/gettingstarted) for installation instructions.  

---

After installing RSpec, add a Gemfile to your project directory called `Gemfile`. In the file add this code:

```ruby
source "https://rubygems.org"

gem "rspec"
```

Inside the directory of your project, run this code from the command line to fetch the rspec gems and resolve dependencies:

```bash
bundle install
```

Note that this adds a file called `Gemfile.lock`. You will never have to touch this code so ignore it. 

---

Now you should be able to run tests from the command line like so:

```bash
rspec
```

We will learn how to write tests and start with the tests running **red** and work to solve it and turn it **green**.

## References

* [RSpec Documentation](https://relishapp.com/rspec)

* [An Introduction to RSpec](http://blog.teamtreehouse.com/an-introduction-to-rspec) - gives a good breakdown of RSpec syntax.

* [RSpec Matchers](https://relishapp.com/rspec/rspec-expectations/docs/built-in-matchers) - important to understand how to use *matchers* in order to write specs. 

* [Better Specs](http://www.betterspecs.org) - Best practices for writing specs