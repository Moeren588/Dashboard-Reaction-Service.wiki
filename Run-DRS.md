## Add optional systemd service files for easier process management

*Thank you to [@robbinonline](https://github.com/robbinonline) for this whole segment!

For users running the **Dashboard Reaction Service** on a persistent Linux host (e.g. Debian, Ubuntu, or Proxmox), it can be very convenient to manage both the *FastF1 Live Timing* and *main.py* session processes using **systemd**.

This removes the need for multiple terminals and allows starting/stopping sessions with one simple command.

---

#### Directory layout assumption
```
/root/Dashboard-Reaction-Service/
```
Python virtual environment:
```
/root/Dashboard-Reaction-Service/venv/
```

---

#### FastF1 Live Timing service
```ini
# File: /etc/systemd/system/fastf1-livetiming.service
[Unit]
Description=FastF1 Live Timing (Dashboard Reaction Service)
After=network.target

[Service]
WorkingDirectory=/root/Dashboard-Reaction-Service
ExecStart=/root/Dashboard-Reaction-Service/venv/bin/python -m fastf1.livetiming save --append cache.txt
Restart=on-failure
User=root
Environment="PATH=/root/Dashboard-Reaction-Service/venv/bin"

[Install]
WantedBy=multi-user.target
```

Usage:
```bash
sudo systemctl start fastf1-livetiming
sudo systemctl stop fastf1-livetiming
sudo systemctl status fastf1-livetiming
```

---

#### Parameterized DRS session service
```ini
# File: /etc/systemd/system/drs@.service
[Unit]
Description=Dashboard Reaction Service (session: %i)
After=network.target

[Service]
WorkingDirectory=/root/Dashboard-Reaction-Service
ExecStart=/root/Dashboard-Reaction-Service/venv/bin/python main.py %i
Restart=on-failure
User=root
Environment="PATH=/root/Dashboard-Reaction-Service/venv/bin"

[Install]
WantedBy=multi-user.target
```

Available session types:
```
practice
q
sq
race
sr
```

Usage:
```bash
sudo systemctl start drs@practice
sudo systemctl start drs@q
sudo systemctl start drs@sq
sudo systemctl start drs@race
sudo systemctl start drs@sr

sudo systemctl stop drs@race
sudo systemctl status drs@race
```

---

#### Reload systemd after adding or editing service files
```bash
sudo systemctl daemon-reload
```

---

#### View logs
```bash
sudo journalctl -u fastf1-livetiming -f
sudo journalctl -u drs@race -f
```

---

#### Quick setup summary
```bash
sudo nano /etc/systemd/system/fastf1-livetiming.service
# Paste the first service, save and exit

sudo nano /etc/systemd/system/drs@.service
# Paste the second service, save and exit

sudo systemctl daemon-reload
sudo systemctl start fastf1-livetiming
sudo systemctl start drs@race
```

Stop the services:
```bash
sudo systemctl stop drs@race
sudo systemctl stop fastf1-livetiming
```

---

Result:
- Managed via systemctl
- Runs inside a Python virtual environment
- No need for multiple open terminals
- Integrates perfectly with automations (e.g., Home Assistant via SSH commands)

---

Example for Home Assistant integration:
(Requires SSH key-based authentication between Home Assistant and your server.)

```yaml
shell_command:
  start_drs_race: "ssh -i /path/to/ssh/key -o StrictHostKeyChecking=no root@<ip> 'systemctl start drs@race'"
  stop_drs_race:  "ssh -i /path/to/ssh/key -o StrictHostKeyChecking=no root@<ip> 'systemctl stop drs@race'"
```