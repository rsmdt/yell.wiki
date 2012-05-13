# Yell 101 - How To: Configuration with YAML

Since version 0.10.0 you may configure Yell via a YAML file. You may place it into `config/yell.yml`. A regular config may look like so:

```ruby
# config/yell.yml

development:
  :adapters:
    - :file:
        :filename: 'log/development.log'

production:
  # set the minimum log level to info
  :level: 'gte.info'

  # define multiple adapters: one for notice and one for error messages
  :adapters:
    # this adapter writes all messages with a log level of warn or lower
    # and writes to production.log
    - :datefile:
        :level: 'lte.warn'
        :filename: 'log/production.log'

    # this adapter writes all messages with a log level of error or higher
    # and writes to error.log
    - :datefile:
        :level: 'gte.error'
        :filename: 'log/error.log'
```

Basically, it means that Yell will write any messages for the **development** environment into the `development.log` file. For the **production** environment it will write any messages from `:info` to `:warn` into the `production.YYYY-MM-DD.log` file and any messages from `:error` onwards into the `error.YYY-MM-DD.log` file. `YYYY-MM-DD` means the Year-month-date of your current time format.

Now, given your the configuration is placed in `config/yell.yml`, you can initialize a Yell instance via:

```ruby
Yell.load! 'config/yell.yml'
```

**NOTE** If you are running `yell-rails`, the gem will expect a configuration file in `config/yell.yml` or otherwise will prompt you to create one there. In case a YAML file is present, it will initialize the Rails logger from that location.