# Yell 101 - How To: Different Adapters for Different Log Levels

Using multiple adapters with different log levels utilized the full potential of what Yell can do for you.

A very common use case is to log notice messages into a general file, whereas exceptions and stack traces go to a designated error.log. The following example defines a Yell logger writing `debug`, `info` and `warn` messages into the 'application.log' and `error` and `warn` messages into the 'error.log'.

```ruby
logger = Yell.new do
  adapter :file, 'application.log', :level => (:debug..:warn)
  adapter :file, 'error.log', :level => :error
end

[ :debug, :info, :warn, :error, :fatal ].each do |level|
  logger.send level, "This is a #{level} message"
end

# === application.log ===
#=> This is a debug message
#=> This is a info message
#=> This is a warn message
# === error.log ===
#=> This is a error message
#=> This is a fatal message
```

You may combine adapters with levels as you like. For instance: one file for every level:

```ruby
logger = Yell.new do
  adapter :file, 'debug.log', :level => Yell.level.at(:debug) 
  adapter :file, 'info.log', :level => Yell.level.at(:info) 
  adapter :file, 'warn.log', :level => Yell.level.at(:warn)
  adapter :file, 'error.log', :level => Yell.level.at(:error)
  adapter :file, 'fatal.log', :level => Yell.level.at(:fatal)  
end
```
