# Caddyfile Auto-Updater

This script automatically updates the IP addresses of Docker containers in a Caddyfile when they change due to container restarts. It ensures that reverse proxy configurations always point to the correct container IPs.

## Features

- Parses the Caddyfile to extract container names and their assigned IP addresses.
- Pings each extracted IP with its port to check availability.
- If an IP is unreachable, the script retrieves the updated container IP from Docker.
- Updates the Caddyfile and reloads Caddy if changes are detected.
- Optional debug mode for detailed logging.

## Requirements

- Python 3
- Docker and Python Docker SDK (`pip install docker`)
- Caddy installed and running

## Installation

1. Clone this repository:

   ```sh
   git clone https://github.com/shephirt/helper_scripts.git
   cd helper_scripts/caddyfile-updater
   ```

2. Install dependencies:

   ```sh
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   deactivate
   ```

3. Ensure the script has execution permissions:

   ```sh
   chmod +x update_caddyfile.py
   ```

## Usage

Run the script using the following command:

```sh
./venv/bin/python3 update_caddyfile.py <docker_network> [--debug]
```

### Parameters

- `<docker_network>`: The name of the Docker network where the containers are running.
- `--debug`: Enables debug mode, providing detailed output and warnings.

### Example Usage

```sh
./venv/bin/python3 update_caddyfile.py extern
```

With debug mode:

```sh
./venv/bin/python3 update_caddyfile.py extern --debug
```

## Logging

The script logs updates to `/var/log/caddy_ip_changes.log`. If a container's IP changes, it is logged along with a timestamp.

## Automating Updates

To automate updates, you can set up a cron job to run the script periodically:

```sh
*/30 * * * * /path/to/venv/bin/python3 /path/to/update_caddyfile.py extern
```

This runs the script every 30 minutes to ensure that Caddy is always using the correct container IPs.

## License

MIT License. Feel free to contribute and improve!
