
DEVELOPMENT SETUP - DTK Client
==============================

Pre-requisites
----------------------

- Make sure you are using Ruby 1.9.3 , use following command to check ruby version <tt>ruby -v</tt>

Git setup
----------------------

- Make sure that you have clone dtk-common in same folder, use: 

```
git clone git@github.com:rich-reactor8/dtk-common.git dtk-common 
```

Make sure that in same folder you have cloned dtk-common project. Also that project is under the same name.

Gem Setup
----------------------

- Make sure that you have bundler gem, check with <tt>gem list bundler</tt>
- If you don't have it install bundler gem <tt>gem install bundler</tt>
- Run bundle from dtk-client folder <tt>bundle install</tt>

Path Setup
----------------------

- Add dtk-client to PATH e.g.

```
export PATH=$PATH:/home/user/dtk-client/bin
```

Development configuration setup
----------------------

- Copy `default.conf` from `lib/config`
- Rename copied file to `local.conf` and place it in `lib/config`
- Set configuration at will, local configuration is git ignored

NOTE: There is client configuration which can be found in `~/dtk/client.conf`. Local configuration takes presedence over any other configuration.

Configuration Setup
----------------------

- Create file <tt>.connection</tt> in you dtk dir (~/dtk) e.g. home/foo-user/dtk/.connection
  there you will define user credentials e.g.

```
username=user
password=pass
```

- Create file <tt>client.conf</tt> in you dtk dir (~/dtk) e.g. home/foo-user/dtk/clinet.conf:

```
# server connection details
server_port=80
secure_connection_server_port=443
secure_connection=true
server_host=instance.dtk.io
```



Run Tests
----------------------

- From dtk-client project root run <tt>rspec</tt>, this will run all unit tests


License
----------------------
DTK Client is released under the GPLv3 license. Please see LICENSE for more details.
