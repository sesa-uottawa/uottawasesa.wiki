# To update the server
- cd to /home folder
- `git status` to check if there are any pending changes (if there are just stash them for now... or delete them)
- `git pull` to pull latest changes from here
- `systemctl stop puma.service` to temp stop the server
- `RAILS_ENV=production rake assets:clean` to clean the assets
- `RAILS_ENV=production rake assets:precompile` to compile new assets
- `systemctl start puma.service` start the server back up
