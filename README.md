# Embedded Systems Monitor

> A modern, feature-rich web dashboard for monitoring and controlling embedded systems with real-time sensor data, GPIO control, and IoT integration

[![Python](https://img.shields.io/badge/Python-3.7+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

## ✨ Features

- 📊 **System Monitoring** - Real-time CPU, memory, disk, and network statistics
- 🌡️ **Sensor Integration** - Ambient temperature sensor with live data refresh (5-second intervals)
- ⚡ **GPIO Control** - Web interface for controlling GPIO pins with interactive wiring guides
- 📡 **MQTT/IoT Support** - Seamless integration with Tasmota ESP32 devices and IoT sensors
- 🎵 **Service Management** - Monitor and control services like Raspotify and Shairport-Sync
- 🌤️ **Weather & Time** - Local weather conditions and world clocks
- 📱 **Responsive Design** - Beautiful glassmorphism UI optimized for all devices
- 📋 **System Logs** - Real-time log viewer with alerts
- 🔧 **Extensible Architecture** - Modular design for easy feature additions
- ⚡ **Performance** - Lightweight and efficient for embedded systems (tested on Raspberry Pi 3B)

## � System Architecture

<img src="docs/images/system-architecture.png" alt="Embedded Systems Monitor Architecture" width="100%" style="border-radius: 8px; margin: 20px 0;"/>

<img src="docs/images/dataflow-diagram.png" alt="Data Flow Diagram" width="100%" style="border-radius: 8px; margin: 20px 0;"/>

## �🚀 Installation

### Prerequisites
- Python 3.7 or higher
- pip and virtualenv
- Git

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/trabelssi/Embedded-Systems-Monitor.git
   cd Embedded-Systems-Monitor
   ```

2. **Create virtual environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   python run.py
   ```

5. **Access the dashboard**
   - Open your browser and navigate to: **http://localhost:5050**
   - The dashboard will display real-time system monitoring and sensor data

For detailed setup and configuration, see **[docs/GETTING_STARTED.md](docs/GETTING_STARTED.md)**

## � Dashboard Interface

<img src="docs/images/dashboard-screenshot.png" alt="Embedded Systems Monitor Dashboard" width="100%" style="border-radius: 8px; margin: 20px 0;"/>

The web dashboard provides:
- **System Metrics** - Real-time CPU, memory, disk, and temperature monitoring
- **Ambient Temperature Sensor** - Live sensor readings updated every 5 seconds
- **GPIO Control Panel** - Interactive pin toggles for LED, relay, and fan control
- **Network Information** - IP address, uptime, and connection status
- **System Logs** - Real-time event streaming and alerts

## �🛠️ Technology Stack

- **Backend**: Flask 3.0+, Python 3.7+
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Server**: Gunicorn, Nginx (production)
- **IoT**: MQTT protocol, Tasmota ESP32 devices
- **GPIO**: libgpiod interface
- **Hardware**: Raspberry Pi (3B+/4/5), Linux-based systems

<img width="1554" height="1011" alt="Screenshot 2025-11-02 at 10 13 56 PM" src="https://github.com/user-attachments/assets/4b9c8f2d-f6a0-4a76-924f-415b1113c251" />


## 🎯 GPIO Control

Control Raspberry Pi GPIO pins through a beautiful web interface:

- **Dynamic Configuration** - Edit `configs/gpio_config.json` to add/remove pins
- **Visual Wiring Guide** - Step-by-step breadboard setup with diagrams
- **REST API** - Full API for automation
- **Real-time Updates** - Live pin state monitoring
- **Supports**: LEDs, Relays, and custom GPIO devices

See **[docs/GPIO.md](docs/GPIO.md)** for complete GPIO documentation.

## 📡 MQTT/IoT Integration

Control Tasmota ESP32 devices and IoT sensors via MQTT:

- **Easy Setup** - Built-in MQTT client with Mosquitto broker support
- **Tasmota Devices** - Control switches, relays, RGB lights, sensors
- **Real-time Control** - Power on/off, dimmer, color picker
- **Device Management** - Add/remove devices via web interface
- **REST API** - Full API for automation
- **Auto-Discovery** - Automatic device detection (coming soon)

See **[docs/MQTT_QUICK_START.md](docs/MQTT_QUICK_START.md)** for 5-minute setup guide and **[docs/MQTT_TASMOTA_GUIDE.md](docs/MQTT_TASMOTA_GUIDE.md)** for complete documentation.

## 📁 Project Structure

```
raspberry-pi-dashboard/
├── app/
│   ├── routes/             # API endpoints and page routes
│   ├── modules/            # Business logic (GPIO, system monitoring)
│   ├── static/             # CSS, JavaScript, images
│   └── templates/          # HTML templates
├── configs/                # JSON configuration files
│   ├── gpio_config.json    # GPIO pin configuration
│   └── system_config.json  # System settings
├── docs/                   # Complete documentation
├── deploy/                 # Production deployment files
├── logs/                   # Application logs (gitignored)
├── requirements.txt        # Python dependencies
├── run.py                  # Development server
└── wsgi.py                 # Production WSGI entry
```

## 🌐 API Endpoints

### System Monitoring
- `GET /api/system/stats` - Quick system stats (~10ms)
- `GET /api/system/info` - Detailed system information
- `GET /api/system/weather` - Weather data
- `GET /api/system/world-clocks` - World time zones

### GPIO Control
- `GET /api/gpio/pins` - List all configured pins
- `POST /api/gpio/pin/<id>/set` - Set pin state
- `POST /api/gpio/pin/<id>/toggle` - Toggle pin state
- `GET /api/gpio/config` - GPIO configuration

### Services
- `GET /api/services/list` - Available services
- `GET /api/services/raspotify/status` - Raspotify status
- `GET /api/services/shairport-sync/status` - Shairport status

See **[docs/API.md](docs/API.md)** for complete API documentation.

## 🔧 Configuration

### GPIO Setup

Edit `configs/gpio_config.json`:

```json
{
  "pins": [
    {
      "id": "gpio_17",
      "gpio_number": 17,
      "name": "LED 1",
      "type": "led",
      "direction": "output",
      "initial_state": "low",
      "group": "LEDs"
    }
  ]
}
```

### Environment Variables

Copy `deploy/environment.example` to `.env` and customize:

```bash
SECRET_KEY=your-secret-key-here
LOG_LEVEL=INFO
```

## 🛠️ Technology Stack

- **Backend**: Flask 3.0, Python 3.7+
- **GPIO**: libgpiod (modern GPIO interface)
- **Server**: Gunicorn + Nginx
- **Monitoring**: psutil
- **Frontend**: Vanilla JavaScript, CSS3 (no frameworks)
- **OS**: Raspberry Pi OS (Debian-based)

## 🚢 Production Deployment

Deploy with systemd and nginx:

```bash
# Copy systemd service
sudo cp deploy/dashboard.service /etc/systemd/system/
sudo systemctl enable dashboard
sudo systemctl start dashboard

# Configure nginx
sudo cp deploy/nginx.conf /etc/nginx/sites-available/dashboard
sudo ln -s /etc/nginx/sites-available/dashboard /etc/nginx/sites-enabled/
sudo systemctl restart nginx
```

See **[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)** for complete deployment guide.

## 📖 Documentation

### Quick Start
- **[Documentation Index](docs/00_INDEX.md)** - Complete documentation guide
- **[Getting Started](docs/GETTING_STARTED.md)** - Setup guide

### GPIO & Hardware
- **[GPIO Guide](docs/GPIO.md)** - GPIO control and configuration
- **[GPIO Wiring Guide](docs/GPIO_WIRING_GUIDE.md)** - Visual breadboard setup
- **[GPIO Pin Reference](docs/GPIO_PIN_REFERENCE.md)** - Complete pinout

### Development
- **[API Reference](docs/API.md)** - Complete API documentation
- **[Adding Services](docs/ADDING_SERVICES.md)** - Extend functionality
- **[Project Structure](docs/STRUCTURE.md)** - Code organization

### Deployment & GitHub
- **[Deployment Guide](docs/DEPLOYMENT.md)** - Production setup
- **[GitHub Setup](docs/GIT_SETUP_GUIDE.md)** - Git best practices
- **[Security Audit](docs/SECURITY_AUDIT.md)** - Security scan report

## 🔒 Security

⚠️ **Important Security Notice**

This dashboard is designed for **personal use on a trusted local network**.

### Security Considerations

- ❌ **No authentication by default** - Add nginx basic auth if exposing to internet
- ❌ **Command execution requires sudo** - Whitelist-protected but be cautious
- ❌ **GPIO control has no auth** - Ensure network is secure
- ✅ **Designed for internal/home network only**

### For Production/Public Network

If exposing to the internet:

1. **Add Authentication**
   ```bash
   # Nginx basic auth
   sudo htpasswd -c /etc/nginx/.htpasswd admin
   ```

2. **Enable HTTPS**
   - Use Let's Encrypt or self-signed certificates
   - See `deploy/nginx-ssl.conf`

3. **Set Strong SECRET_KEY**
   ```bash
   export SECRET_KEY=$(python -c 'import secrets; print(secrets.token_hex(32))')
   ```

4. **Review Command Whitelist**
   - Check `app/routes/tools.py` for allowed commands
   - Disable terminal execution if not needed

5. **Firewall Rules**
   ```bash
   sudo ufw allow from 192.168.1.0/24 to any port 5050
   ```

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

**Copyright © 2026 Trabelsi Mohamed Amine**

## 👨‍💻 Author

**Trabelsi Mohamed Amine**

- 🔗 [LinkedIn](https://linkedin.com/in/trabelsi-amine)
- 🐙 [GitHub](https://github.com/trabelssi)

---

<div align="center">
  Built with ❤️ for embedded systems enthusiasts
</div>

## 🎯 Use Cases

- Monitor Raspberry Pi system health
- Control GPIO-connected devices (LEDs, relays, sensors)
- Manage music streaming services
- View logs and diagnostics
- Central dashboard for home automation
- IoT device hub

## 🧪 Testing

Test GPIO setup:
```bash
python test_gpio.py
```

Test API endpoints:
```bash
./scripts/test_new_endpoints.sh
```

## 📋 Requirements

- **Hardware**: Raspberry Pi 3B or newer (1GB+ RAM)
- **OS**: Raspberry Pi OS (Debian-based)
- **Python**: 3.7 or higher
- **Optional**: LEDs, relay modules, breadboard for GPIO testing

## 🤝 Contributing

This is a personal hobby project, but contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 🐛 Troubleshooting

**Dashboard not loading?**
```bash
# Check if running
ps aux | grep gunicorn

# Check logs
tail -f logs/app.log
```

**GPIO in simulation mode?**
```bash
# Run with sudo for GPIO access
sudo venv/bin/python run.py

# Or configure udev rules (see docs/GPIO.md)
```

**API not responding?**
```bash
curl http://localhost:5050/api/system/health
```

See **[docs/GPIO.md](docs/GPIO.md#troubleshooting)** for more solutions.

## 📜 License

MIT License - See [LICENSE](LICENSE) for details

## 🙏 Acknowledgments

- Built with ❤️ for Raspberry Pi enthusiasts
- Inspired by home automation and maker communities
- Uses libgpiod for modern GPIO control

## ⚠️ Disclaimer

This software is provided "as-is" for educational and personal use. Use at your own risk, especially when controlling hardware or running system commands. Always follow electrical safety guidelines when working with GPIO pins.

---

**Made with ❤️ for Raspberry Pi** • Star ⭐ this repo if you find it useful!

## 📞 Support

- **Documentation**: [docs/00_INDEX.md](docs/00_INDEX.md)
- **Issues**: Use GitHub Issues for bugs and feature requests
- **Discussions**: Use GitHub Discussions for questions

---

*Optimized for Raspberry Pi 3B • Tested on Raspberry Pi OS*
