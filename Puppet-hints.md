Debug puppet by inserting:

```
    Puppet::Util::Log.level = :debug
    Puppet::Util::Log.newdestination(:console)
```

Run a single spec with `bundle exec rspec modules/ida_apps/spec/defines/ida_apps_ida_app_base_spec.rb`