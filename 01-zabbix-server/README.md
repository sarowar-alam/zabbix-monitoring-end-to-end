# Zabbix (latest LTS) — Server

**Instance:** `zabbix-server` · t3.medium · latest Ubuntu LTS · Public subnet · EIP attached  
**Listens on:** TCP 8080 (Web UI) · TCP 10051 (proxy check-in, agent data)  
**Database:** PostgreSQL 16 (local)

> The install script auto-detects the latest Zabbix LTS and your Ubuntu version at install
> time, then pins to that version — re-running the script never silently upgrades the major
> version. The manual steps below show Zabbix 7.0 / Ubuntu 24.04 as a concrete example only;
> substitute the versions reported by `/etc/os-release` and https://repo.zabbix.com/zabbix/ instead.

---

## Automated Install

```bash
# 1. SSM into the server
aws ssm start-session --target <zabbix-server-instance-id> \
    --profile sarowar-ostad --region ap-south-1

# 2. Clone repo and run
sudo -s
git clone https://github.com/sarowar-alam/zabbix-monitoring-end-to-end.git
cd zabbix-monitoring-end-to-end
bash 01-zabbix-server/install-server.sh 'YourPassword'
```

The script handles all steps idempotently — safe to re-run.

---

## Manual Install

### Step 1 — System Update

```bash
sudo -s
export DEBIAN_FRONTEND=noninteractive
apt-get update -y && apt-get upgrade -y
```

### Step 2 — Install PostgreSQL

```bash
apt-get install -y postgresql postgresql-contrib
systemctl enable postgresql && systemctl start postgresql
```

### Step 3 — Create Database User and Database

```bash
sudo -u postgres psql <<'PSQL'
CREATE USER zabbix WITH PASSWORD 'YourPassword';
CREATE DATABASE zabbix OWNER zabbix;
PSQL
```

### Step 4 — Add Zabbix 7.0 Repository

```bash
wget -q https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.0+ubuntu24.04_all.deb \
     -O /tmp/zabbix-release.deb
dpkg -i /tmp/zabbix-release.deb
apt-get update -y
```

### Step 5 — Install Packages

```bash
apt-get install -y \
  zabbix-server-pgsql \
  zabbix-frontend-php \
  php-pgsql \
  php-cli \
  zabbix-nginx-conf \
  zabbix-sql-scripts \
  zabbix-agent \
  zabbix-sender
```

> `php-pgsql` is the unversioned meta-package — it installs whichever PHP version is
> Ubuntu's default, avoiding a hardcoded `phpX.Y-pgsql` that breaks on other releases.
> `php-cli` is included explicitly so the `php` command is guaranteed to exist for PHP-version
> detection (it is not a reliable transitive dependency of the packages above).

### Step 6 — Import Database Schema

The schema path has changed between Zabbix major versions (e.g. 7.0 vs 8.0+), so resolve it
dynamically instead of hardcoding it:

```bash
SCHEMA_PATH=$(dpkg -L zabbix-sql-scripts | grep -m1 'postgresql/server.sql.gz')
zcat "${SCHEMA_PATH}" | sudo -u zabbix psql zabbix
```

### Step 7 — Write `/etc/zabbix/zabbix_server.conf`

Replace the entire file with the content below.  
Substitute `YourPassword` with your actual DB password.

```bash
cat > /etc/zabbix/zabbix_server.conf <<'EOF'
# Zabbix Server 7.0 — /etc/zabbix/zabbix_server.conf

# ── Database ──────────────────────────────────────────────────────────────────
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=YourPassword

# ── Network ───────────────────────────────────────────────────────────────────
ListenPort=10051
ListenIP=0.0.0.0

# ── Logging ───────────────────────────────────────────────────────────────────
LogFile=/var/log/zabbix/zabbix_server.log
LogFileSize=0
PidFile=/run/zabbix/zabbix_server.pid
SocketDir=/run/zabbix

# ── Performance ───────────────────────────────────────────────────────────────
StartPollers=5
StartTrappers=5
StartPingers=1
StartDiscoverers=1
CacheSize=8M
HistoryCacheSize=16M
TrendCacheSize=4M

# ── Timeouts & Paths ──────────────────────────────────────────────────────────
Timeout=4
FpingLocation=/usr/bin/fping
Fping6Location=/usr/bin/fping6
LogSlowQueries=3000
SNMPTrapperFile=/var/log/snmptrap/snmptrap.log
StatsAllowedIP=127.0.0.1

# ── Include ───────────────────────────────────────────────────────────────────
Include=/etc/zabbix/zabbix_server.conf.d/*.conf
EOF
```

### Step 8 — Write `/etc/zabbix/nginx.conf`

```bash
PRIVATE_IP=$(hostname -I | awk '{print $1}')

cat > /etc/zabbix/nginx.conf <<EOF
server {
        listen          8080;
        server_name     ${PRIVATE_IP};

        root    /usr/share/zabbix;

        index   index.php;

        location = /favicon.ico {
                log_not_found   off;
        }

        location / {
                try_files       \$uri \$uri/ =404;
        }

        location /assets {
                access_log      off;
                expires         10d;
        }

        location ~ /\.ht {
                deny            all;
        }

        location ~ /(api\/|conf[^\.]|include|locale) {
                deny            all;
                return          404;
        }

        location /vendor {
                deny            all;
                return          404;
        }

        location ~ [^/]\.php(/|$) {
                fastcgi_pass    unix:/var/run/php/zabbix.sock;
                fastcgi_split_path_info ^(.+\.php)(/.+)$;
                fastcgi_index   index.php;

                fastcgi_param   DOCUMENT_ROOT   /usr/share/zabbix;
                fastcgi_param   SCRIPT_FILENAME /usr/share/zabbix\$fastcgi_script_name;
                fastcgi_param   PATH_TRANSLATED /usr/share/zabbix\$fastcgi_script_name;

                include fastcgi_params;
                fastcgi_param   QUERY_STRING    \$query_string;
                fastcgi_param   REQUEST_METHOD  \$request_method;
                fastcgi_param   CONTENT_TYPE    \$content_type;
                fastcgi_param   CONTENT_LENGTH  \$content_length;

                fastcgi_intercept_errors        on;
                fastcgi_ignore_client_abort     off;
                fastcgi_connect_timeout         60;
                fastcgi_send_timeout            180;
                fastcgi_read_timeout            180;
                fastcgi_buffer_size             128k;
                fastcgi_buffers                 4 256k;
                fastcgi_busy_buffers_size       256k;
                fastcgi_temp_file_write_size    256k;
        }
}
EOF

rm -f /etc/nginx/sites-enabled/default
```

### Step 9 — Write `/etc/zabbix/zabbix_agentd.conf`

The server monitors itself via its local agent (server polls agent on localhost).

```bash
cat > /etc/zabbix/zabbix_agentd.conf <<'EOF'
# Zabbix Agent — zabbix-server (self-monitoring)
# Server polls its own agent on 127.0.0.1:10050

PidFile=/run/zabbix/zabbix_agentd.pid
LogFile=/var/log/zabbix/zabbix_agentd.log
LogFileSize=0

# Only localhost is allowed to poll (passive mode — server polls itself)
Server=127.0.0.1
# ServerActive disabled — passive mode only

Hostname=zabbix-server

Include=/etc/zabbix/zabbix_agentd.d/*.conf
EOF

mkdir -p /etc/zabbix/zabbix_agentd.d
```

### Step 10 — Enable and Start Services

```bash
PHP_VERSION=$(php -r 'echo PHP_MAJOR_VERSION.".".PHP_MINOR_VERSION;')
systemctl enable  zabbix-server zabbix-agent nginx "php${PHP_VERSION}-fpm"
systemctl restart zabbix-server zabbix-agent nginx "php${PHP_VERSION}-fpm"
```

### Step 10 — Verify

```bash
for svc in zabbix-server zabbix-agent nginx "php${PHP_VERSION}-fpm"; do
  systemctl is-active --quiet "$svc" && echo "[OK] $svc" || echo "[!!] $svc FAILED"
done

# Check server log for errors
tail -20 /var/log/zabbix/zabbix_server.log
```

---

## Web Setup Wizard

Open `http://<EIP>:8080` in your browser and complete the 7-step wizard:

| Step | Value |
|------|-------|
| Database type | PostgreSQL |
| Database host | `localhost` |
| Database port | `0` (default 5432) |
| Database name | `zabbix` |
| User | `zabbix` |
| Password | `YourPassword` |
| Zabbix server host | `localhost` |
| Zabbix server port | `10051` |
| Timezone | `Asia/Kolkata` |

**Login:** `Admin` / `zabbix` — **change the password immediately.**

---

## Add Server as a Monitored Host

After completing the wizard, add the server itself as a host so Zabbix monitors its own CPU, memory, and disk.

**Configuration → Hosts → Create host**

| Tab | Field | Value |
|-----|-------|-------|
| Host | Host name | `zabbix-server` |
| Host | Monitored by proxy | *(leave empty — self-monitored via localhost)* |
| Host | Groups | `Linux servers` |
| Interfaces | Type | Agent |
| Interfaces | IP address | `127.0.0.1` |
| Interfaces | Port | `10050` |
| Interfaces | Connect to | IP |
| Templates | | `Linux by Zabbix agent` |

Click **Add**. The host will go green immediately since the agent is local.

---

## Troubleshooting

```bash
# Server not starting
journalctl -u zabbix-server -n 50

# Database connection refused
sudo -u postgres psql -c "\l"           # list databases
sudo -u postgres psql -c "\du"          # list users

# Nginx port conflict
nginx -t                                 # test config
ss -tlnp | grep 8080                    # check who owns port 8080

# PHP-FPM socket missing
ls -la /var/run/php/zabbix.sock
```

---

## Files in This Directory

| File | Purpose |
|------|---------|
| `install-server.sh` | Automated install script (idempotent) |
| `zabbix_server.conf.template` | Config template with placeholders |
| `nginx.conf.template` | Nginx config template |
