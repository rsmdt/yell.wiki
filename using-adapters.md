# How To: Using Adapters

Yell allows you to attach adapters in various combinations. This document will cover their basic usage. For more advanced configurations, you continue to reading: [How To: Different Adapters for Different Log Levels](https://github.com/rudionrails/yell/wiki/different-adapters-for-different-log-levels)

## Explicit Adapter Usage

Instead of defining `logger = Yell.new STDOUT`, you may also define it as follows:

```ruby
logger = Yell.new do
  adapter STDOUT
end
```

While logging to `STDOUT` or `STDERR` remains trivial, you will need to be more concise when logging to files. The following definitions are all equal and will result in using the build-in `File` adapter:

```ruby
# 1. Shortcut
logger = Yell.new 'development.log'

# 2. Shortcut (more concise)
logger = Yell.new :file, 'development.log'

# 3. Explicit
logger = Yell.new do
  adapter :file, 'development.log'
end
```

**NOTE:** You are not able to default to the `File` adapter with the shortcut: `adapter 'development.log'`. In that case, you need to tell which adapter to use.


## The `Datefile` Adapter

In many scenarios, you will want to have one file for each day, e.g. rollover of the log. This is where the `Datefile` adapter comes into place. A basic datefile adapter is defined as follows:

```ruby
logger = Yell.new :datefile, 'development.log'

# The same logger defined within the block
logger = Yell.new do
  adapter :datefile, 'development.log'
end
```

Although you have provided `development.log` as filename, by default, the adapter will replace it with `development.YYYYMMDD.log`, e.g. `development.20121224.log`. The standard is a daily log rotate, but you are able to change that to your own likings. You only need to pass a `:date_pattern` option to the adapter, which will respect any possible string for Ruby's [strftime](http://www.ruby-doc.org/core-1.9.3/Time.html#method-i-strftime) method.

### Example: Rotate the log every hour

Let's assume that `Time.now` results to `2012-12-24 15:00:30 +0100`

```ruby
logger = Yell.new do
  adapter :datefile, 'development.log', :date_pattern => "%Y%m%d-%H"
end

logger.info "Hello World!"
```

The message would be logged into `development.20121224-15.log`. Any later hour will go into a new log file.

### Example: Rotate the log every week

```ruby
logger = Yell.new do
  adapter :datefile, 'development.log', :date_pattern => "%Y-week-%V"
end

logger.info "Hello World!"
```

The message would be logged into `development.2012-week-52.log`