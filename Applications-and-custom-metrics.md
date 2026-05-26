Kula provides application monitoring with native support for popular server services like Docker/Podman containers, nginx, and PostgreSQL. With custom metrics it also allows you to track virtually any application.

> [!IMPORTANT]
> Security Note: Enabling applications monitoring requires a relaxation of the Landlock sandbox restrictions. Please refer to our [Security](https://github.com/c0m4r/kula/wiki/Security#landlock) wiki to learn more.

# Native Integrations

## Nginx Monitoring

Kula integrates with the stub_status module to collect real-time performance data. The agent connects directly to your designated status URL to parse and report metrics.

Requires: nginx compiled with --with-http_stub_status_module

Sample nginx configuration:

```nginx
server {
    listen       127.0.0.1:80;
    listen       [::1]:80;
    server_name  localhost;

    location /status {
      stub_status;
      allow 127.0.0.1;
      deny all;
      access_log /dev/null;
    }
}
```

Kula configuration:

```yaml
applications:
  nginx:
    enabled: true
    status_url: "http://localhost/status"
```

## Apache2 Monitoring

Kula integrates with the mod_status module to collect real-time performance data. The agent connects directly to your designated status URL to parse and report metrics.

Requires: a2enmod status

Sample apache2 configuration:

```apache
<VirtualHost *:80>
    DocumentRoot "/tmp"
    ServerName localhost
    <Location /server-status>
        SetHandler server-status
        Require local
    </Location>
</VirtualHost>
```

Kula configuration:

```yaml
applications:
  apache2:
    enabled: true
    status_url: "http://localhost/server-status?auto"
```

## PostgreSQL Monitoring

Database insights are gathered via a dedicated read-only user. Kula executes optimized SQL queries to monitor the health and performance of your PostgreSQL instances.

Connects via lib/pq. Supports TCP and Unix socket.

PostgreSQL configuration:

```bash
sudo -u postgres psql
```

```sql
CREATE ROLE kula_monitor WITH LOGIN PASSWORD 'changeme';
-- pg_monitor grants read access to pg_stat_*, pg_database_size, etc.
-- No table-level permissions needed.
GRANT pg_monitor TO kula_monitor;
```

pg_hba.conf — add before any "reject" rules:

```
host    postgres    kula_monitor    127.0.0.1/32    scram-sha-256
```

Then reload: sudo systemctl reload postgresql

Kula configuration:

```yaml
applications:
  postgres:
    enabled: true
    host: "localhost"
    port: 5432
    user: "kula_monitor"
    password: ""
    dbname: "postgres"
    sslmode: "disable"
```

For Unix socket: set host to socket directory, port to 0.

## MySQL / MariaDB monitoring

Connects via go-sql-driver/mysql. Supports TCP and Unix socket.

For Unix socket: set host to the socket path (e.g. /var/run/mysqld/mysqld.sock), port to 0.

Quick setup:

```bash
sudo mysql
```

Create a read-only monitoring user:

```sql
CREATE USER 'kula_monitor'@'127.0.0.1' IDENTIFIED BY 'secret';
GRANT PROCESS, REPLICATION CLIENT ON *.* TO 'kula_monitor'@'127.0.0.1';
FLUSH PRIVILEGES;
```

Kula configuration:

```yaml
applications:
  mysql:
    enabled: true
    host: "127.0.0.1"
    port: 3306
    user: "kula_monitor"
    password: "secret"
    # Database to connect to. Leave empty — SHOW GLOBAL STATUS and
    # @@max_connections are server-wide and don't require a database.
    dbname: ""
```

## Container Monitoring (Docker & Podman)

Kula features native, socket-based monitoring for Docker and Podman, with auto-discovery enabled by default for all active containers.

* Filtering: You can use inclusion/exclusion rules based on Container Name or ID to focus on specific workloads.
* Fallback Mechanism: If the socket is unavailable, Kula falls back to raw cgroups. Note that in fallback mode, container name mapping is unavailable, and metrics are reported via IDs.

```yaml
applications:
  # Container monitoring (Docker / Podman)
  # Discovery modes (logged at startup):
  #   - "socket": uses the container runtime API for discovery + cgroups v2 for metrics
  #   - "cgroups": fallback when no socket is available (no container name mapping)
  # The socket_path is auto-detected by default; set it explicitly if using a
  # non-standard location or rootless Podman.
  containers:
    enabled: true
    # socket_path: "/var/run/docker.sock"
    # Filter by container name or ID prefix. Empty = monitor all running containers.
    # containers: ["my-app", "postgres-db"]
```

> [!IMPORTANT]
> The user you're running kula on must have permissions to read docker unix socket. On Debian/Ubuntu you can simply add kula user to the docker group with `usermod -a -G docker kula`

# Custom Metrics & Extensibility

If a native module doesn't exist for your specific use case, you can define Custom Metrics.

By sending data to Kula’s exposed Unix socket, you can monitor literally anything. These custom data points can be assigned to individual graphs or aggregated together.

```yaml
applications:
  # Custom metrics via Unix socket
  # Define chart groups with metric names, units, and Y-axis maxima.
  # Kula creates a Unix socket at <storage_dir>/kula.sock to receive data.
  #
  # Send data from any script or program:
  #   echo '{"custom":{"cpu_fans":[{"fan1":4423},{"fan2":8512}]}}' | socat - UNIX-CONNECT:/var/lib/kula/kula.sock
  #
  # Each group becomes a chart card. Each metric in the group becomes a line.
  # custom:
  #   cpu_fans:
  #     - name: fan1
  #       unit: RPM
  #       max: 5000
  #     - name: fan2
  #       unit: RPM
  #       max: 10000
  #   room_temp:
  #     - name: ambient
  #       unit: °C
  #       max: 50
```