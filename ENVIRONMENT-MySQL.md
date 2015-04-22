# MySQL

### Install MySQL with Homebrew
```shell
brew install mysql
```

### Configure MySQL
Copy the default my-default.cnf file to the MySQL Homebrew Cellar directory where it will be loaded on application start
```shell
cp -v $(brew --prefix mysql)/support-files/my-default.cnf $(brew --prefix)/etc/my.cnf
```

This will configure MySQL to allow for the maximum packet size, only appropriate for a local or development server. Also, we'll keep each InnoDB table in separate files to keep ibdataN-type file sizes low and make file-based backups, like Time Machine, easier to manage multiple small files instead of a few large InnoDB data files.
```shell
cat >> $(brew --prefix)/etc/my.cnf <<'EOF'
 
max_allowed_packet = 1073741824
innodb_file_per_table = 1
EOF
```

Uncomment the sample option for `innodb_buffer_pool_size` to improve performance
```shell
sed -i '' 's/^#[[:space:]]*\(innodb_buffer_pool_size\)/\1/' $(brew --prefix)/etc/my.cnf
```

### Start MySQL using OS X’s `launchd`
First, create the ~/Library/LaunchAgents folder if it doesn't already exist, copy the startup plist into it, and then start MySQL
```shell
[[ ! -d ~/Library/LaunchAgents ]] && mkdir -v ~/Library/LaunchAgents
```
```shell
ln -sfv $(brew --prefix mysql)/homebrew.mxcl.mysql.plist ~/Library/LaunchAgents/
```
```shell
launchctl load -Fw ~/Library/LaunchAgents/homebrew.mxcl.mysql.plist
```

By default, MySQL’s root user has an empty password from any connection. You are advised to run `mysql_secure_installation` and at least set a password for the root user:
```shell
$(brew --prefix mysql)/bin/mysql_secure_installation
```
