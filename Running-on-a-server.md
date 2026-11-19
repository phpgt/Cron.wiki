On Linux servers using systemd, run one service per project to keep its cron runner active. The service runs as the application's user, starts at boot, and restarts the scheduler if it exits.

The service commands below are available in `phpgt/cron` v1.3.0 and `phpgt/gtcommand` v1.4.0. Installing the library or creating a project `crontab` file does not start a scheduler automatically.

## Generate the service

From the project root, validate the schedule and generate a service file:

```bash
cd /var/www/example
sudo -u www-data /usr/bin/php8.5 vendor/bin/cron --validate
sudo -u www-data /usr/bin/php8.5 vendor/bin/cron --generate-service \
  --user www-data \
  --group www-data \
  --php-binary /usr/bin/php8.5
```

Replace the project path, user, group and PHP executable with those appropriate for the application. The application user needs permission to read the project and write any files its jobs produce. Generating the service also requires permission to write `cron.service` in the project root.

If we use the global `gt` command, we can replace `vendor/bin/cron` with the absolute path to `gt`, followed by `cron`. For example:

```bash
sudo -u www-data /var/www/.config/composer/vendor/bin/gt cron \
  --generate-service \
  --user www-data \
  --group www-data \
  --php-binary /usr/bin/php8.5
```

The generated `cron.service` uses the project root as its working directory and runs the project's `vendor/bin/cron --watch`. This reads the project's `crontab` and keeps waiting for future jobs. Without `--watch`, the runner checks for due jobs once and exits.

The defaults are the owner and group of the project's `vendor` directory, the PHP binary used to generate the service, and the project's `vendor/bin/cron`. We can override these with `--user`, `--group`, `--php-binary`, `--working-directory`, and `--cron-binary`. `--restart-seconds` sets the restart delay, which defaults to 10 seconds.

## Install and start

Review the generated `cron.service`, then install it with system privileges:

```bash
sudo /usr/bin/php8.5 vendor/bin/cron --install-service
```

Alternatively, using the global command:

```bash
sudo /var/www/.config/composer/vendor/bin/gt cron --install-service
```

Installation links the project's `cron.service` into `/etc/systemd/system`, reloads systemd, enables the service at boot, and starts it immediately. The scheduler itself runs as the user specified in the service, even though installation requires root.

The service name is the project directory's final component followed by `-cron.service`. For `/var/www/example`, it is `example-cron.service`. Give projects distinct directory names if they need separate services on the same server.

Use `--install-service --no-start` to enable the service at boot without starting it immediately. If `cron.service` already exists, installation uses that file; it does not regenerate it.

## Check status and logs

```bash
systemctl status example-cron.service
journalctl -u example-cron.service -f
```

The service sends scheduler output and errors to the journal. Child scripts' stdout and stderr are discarded by the bundled runner, so jobs should record their own results where appropriate; see [[Running the runner#Child command output]].

## Deployments and schedule changes

Restart the service after changing `crontab` so the runner reloads the schedule. Restart it after deploying updated runner code too:

```bash
sudo systemctl restart example-cron.service
```

If the generated `cron.service` changes, run `sudo systemctl daemon-reload` before restarting. Keep the service file at its installed path because systemd links to it.

Run a single scheduler for each project to avoid executing jobs twice. To stop scheduling and prevent startup at boot:

```bash
sudo systemctl disable --now example-cron.service
```
