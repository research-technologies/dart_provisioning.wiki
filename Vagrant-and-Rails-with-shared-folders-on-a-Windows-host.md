The default (VirtualBox) shared folders in vagrant are slow. Trying to use shared folders for rails development in vagrant is painful. Things waiting minutes for a small test suite to run.

NFS is much faster.

NFS isn't supported on windows. Except it is with https://github.com/winnfsd/vagrant-winnfsd

```
# Install
vagrant plugin install vagrant-winnfsd

# Edit Vagrantfile
# A private dhcp network is required for NFS to work (on Windows hosts, at least)
config.vm.network "private_network", type: "dhcp"

# add ', nfs:true' to each shared folder
```

**BUT ... NFS is case-insensitive.** This means that anything going into your shared folder that might depend on case-sensitivity can cause errors. For rails, this can cause errors like so:

```
Errno::EEXIST at / File exists @ dir_s_mkdir - tmp/cache/assets/sprockets/v3.0/Pd
```

**Solution - set the RAILS_TMP directory to elsewhere on the machine**

First set ENV['RAILS_TMP'] (eg. in .env or .rbenv-vars or directory - however you normally set environment variables):
```
RAILS_TMP=/path/outside/shared/folder
```

Then configure this in config/application.rb or config/environments/development.rb:
```
config.assets.cache_limit = 50.megabytes

  config.assets.configure do |env|
    env.cache = Sprockets::Cache::FileStore.new(
        File.join(ENV['RAILS_TMP'], 'cache/assets'),
        config.assets.cache_limit,
        env.logger
    )
  end
```
via: https://stackoverflow.com/questions/35077463/change-temporary-directory-in-rails-4
