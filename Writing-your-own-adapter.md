# Writing Your Own Adapter (work in Progress)

Writing an adapter is really easy. Before you start, you might want to read the [Yell::Adapters::Base](https://github.com/rudionrails/yell/blob/master/lib/yell/adapters/base.rb) class to get familiar with it.

In order to implement your own adapter, it should inherit from `Yell::Adapters::Base`. The following example will implement an adapter that simply calls `puts` upon writing a message. 

```ruby
class MyPutsAdapter < Yell::Adapters::Base
  # The close method must be implemented - even though it does 
  # nothing in this example. It is used to close an IO stream, 
  # a database connection or any foreign function interface that
  # you are sending a log message to. 
  def close
    puts "Going to close"
  end

  private

  # The Write method is where the magic happens. It receives a
  # Yell::Event instance.
  def write!( event )
    puts event.message
  end
end

# Lastly, you need to register the just created adapter to Yell.
Yell::Adapters.register( :puts, MyPutsAdapter )
```

You can call the above example as follows:

```ruby
logger = Yell.new :puts
logger.info "Hello World"
#=> Hello World
```