## Usage
The service requires two separate processes running in two separate terminals.

### 1. Start the FastF1 Live Timing Client
In your first terminal, activate the virtual environment and run the following command. This will connect to the F1 servers and start saving live data to the cache file.

```bash
python -m fastf1.livetiming save --append cache.txt
```

>[!NOTE]
>    The livetiming starts broadcasting around 5 min before event start. The connection times out after
>    60s of no broadcasts. So be aware and not start the livetiming too early as it will cut your connection.

### 2. Start the DRS Service
In a second terminal, activate the virtual environment and run the `main.py` script. The command requires a session type argument and accepts optional flags. When running, the service will start reading from `cache.txt` (or file defined in `config.py`) and publishing events to your MQTT broker.

**Syntax**:
```bash
python main.py <session_type> [options]
```

**Example:**
```bash
python main.py qualifying --force-lead "Ferrari"
```

#### Arguments
* <session_type>**(Required)**: Specifies the type of session to monitor. Valid options are:
  * `practice`(or `p`, `fp`)
  * `qualifying`(or `q`, `"sprint qualifying"`, `sq`) 
  * `race`(or `p`, `"sprint race"`, `sr`) 
* `--force-lead <TEAM_NAME>`**(Conditionally Required):** Sets an initial leader state on startup. This can be smart to use during races to ensure the leader is set in the system from the start.
  * **Optional** for `practice` and `qualifying`
  * **Required** for `race` sessions **unless** you are resuming from a session cache.

> [!IMPORTANT]
> **Why is `--force-lead` required for races?**
>
> It is *not* unthinkable that something will happen before a race lead change is detected by the service in a race (think turn 1). If there are any flags or safety cars before a lead has been detected by the service, it will **not** be able to set the correct lead team back when we go back to full racing. So say Piastri is leading down to turn 1 and your living room shines bright Papaya, then a safety car incident happens and your lights flash yellow. When the safety car goes back in the service will know to broadcast that we are back to racing conditions, but will not be able to say "oh and this is the lead".
> 
> Providing the P1 team at the start (e.g. `python main.py race -fl "McLaren"`) ensures your automations are correct from the moment the lights go out.


## Add optional systemd service files for easier process management

*Thank you to [@robbinonline](https://github.com/robbinonline) for this whole segment!*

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