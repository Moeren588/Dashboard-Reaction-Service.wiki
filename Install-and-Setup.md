## Requirements

### Prerequisites
* Python 3.9+
* A running Home Assistant instance.
* An MQTT Broker (the Mosquitto Broker add-on for Home Assistant is a great choice).
* Smart lights/devices configured in Home Assistant (e.g., Philips Hue to respond to the events).

### Project Files
Before running, you must create two configuration files (easiest is to duplicate the two template files in the project and remove the `_template` suffix):

1. `mqtt_config.py`: Holds your MQTT broker credentials.
```python
MQTT_BROKER_IP = "0.0.0.0" 
MQTT_PORT = 1883 # For unsecure communication running over local network
MQTT_USERNAME = "service_user_name"
MQTT_PASSWORD = "your_strong_password" # MQTT password that's also present in your Home Assistant
```
2. `config.py`: Contains key variables for the service.
```python
CACHE_FILENAME = 'cache.txt'  # Important that this matches the one Fast-F1 Livetiming writes to

PUBLISH_DELAY = 54

SESSION_CACHING_ENABLED = True
SESSION_CACHING_INTERVAL = 10
```

> [!NOTE]
> **A Note on the `PUBLISH_DELAY`**
> 
> You might wonder why there's a delay between the script receiving a message and publishing it to MQTT. This is the most important setting for syncing the service with what you see on screen.
>
> The official F1 timing data, which this tool uses via the FastF1 API, often arrives many seconds (some report up to a minute!) **before** you see the corresponding action on your F1TV or television broadcast. This is due to natural broadcast and streaming delays.
> 
>The `PUBLISH_DELAY` variable lets you add a buffer to compensate for this. By setting a delay, you ensure that when your lights change color for a new leader or a safety car, it happens at the exact moment you see it on your screen, not seconds beforehand.
>
> You'll need to fine-tune this value based on your specific broadcast: 
> - A good-guess starting point is often between **50 and 60 seconds.** (based on personal experience)
> - Remember, you can adjust this delay live using the **Delay Calibration** buttons in Home Assistant once the session has started.

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/Moeren588/Dashboard-Reaction-Service
cd Dashboard-Reaction-Service
```

### 2. Create a Python Virtual Environment (Optional, but Recommended!)
```bash
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Create Configuration Files
Create (or duplicate the template files) the mqtt_config.py and config.py file as described in the Requirements section above. If you decide to duplicate, make sure you rename the files so they're name `config.py` and `mqtt_config.py`