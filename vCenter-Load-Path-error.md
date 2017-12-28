You've attempted to do a `gem install kitchen-vcenter` to inject the `kitchen-vcenter` into your ChefDK.

You run your first `kitchen list` and you see this:

```
~/vim-cookbook$ kitchen list
>>>>>> ------Exception-------
>>>>>> Class: Kitchen::ClientError
>>>>>> Message: Could not load the 'vcenter' driver from the load path. Please ensure that your driver is installed as a gem or included in your Gemfile if using Bundler.
>>>>>> ----------------------
>>>>>> Please see .kitchen/logs/kitchen.log for more details
>>>>>> Also try running `kitchen diagnose --all` for configuration
```

Ouch. Not delightful. It seems we have a bug with [appbundler #33][appbundler] and for the time being, you'll need to work around it via something like this:

```
~/vim-cookbook$ /opt/chefdk/embedded/bin/kitchen list
Please report a bug if this causes problems.
Instance             Driver   Provisioner  Verifier  Transport  Last Action    Last Error
default-ubuntu-1604  Vcenter  ChefZero     Inspec    Ssh        <Not Created>  <None>
default-centos-7     Vcenter  ChefZero     Inspec    Ssh        <Not Created>  <None>
```


If you are using Windows you might have to run something like the following if you are injecting into the ChefDK.

```
PS C:\Users\jj\chef\test> C:\opscode\chefdk\embedded\bin\bundle exec kitchen create
PS C:\Users\jj\chef\test> bundle exec C:\opscode\chefdk\embedded\bin\kitchen list
Instance             Driver   Provisioner  Verifier  Transport  Last Action    Last Error
default-ubuntu-1604  Vcenter  ChefZero     Inspec    Ssh        <Not Created>  <None>
default-centos-7     Vcenter  ChefZero     Inspec    Ssh        <Not Created>  <None>
PS C:\Users\jj\chef\test> bundle exec C:\opscode\chefdk\embedded\bin\kitchen create
-----> Starting Kitchen (v1.19.2)
-----> Creating <default-ubuntu-1604>...
-----> Creating <default-centos-7>...
```

[appbundler]: https://github.com/chef/appbundler/issues/33