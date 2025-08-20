# Network Interface Utilization Monitoring

Welcome to the **Network Interface Utilization Monitoring** wiki! This Python tool is designed for network engineers to collect and analyze interface traffic from Cisco NX-OS devices. It leverages multi-threading and a priority queue to efficiently identify and rank the highest-traffic interfaces, delivering quick reports through the command-line interface (CLI) and text files.

## Table of Contents
- [About](#about)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## About
This tool is built for network engineers who need to monitor and analyze interface traffic on Cisco NX-OS devices. By utilizing multi-threading, it ensures efficient data collection, while a priority queue ranks interfaces by traffic volume. The tool generates concise reports accessible via the CLI or saved as text files, making it easy to identify high-traffic interfaces and optimize network performance.

## Features
- **Multi-threaded Data Collection**: Efficiently gathers interface traffic data from multiple Cisco NX-OS devices simultaneously.
- **Priority Queue Ranking**: Automatically ranks interfaces based on traffic volume for quick identification of high-utilization interfaces.
- **CLI and Text File Reports**: Provides instant feedback through the command line and detailed reports in text files for further analysis.
- **Cisco NX-OS Compatibility**: Tailored for Cisco NX-OS devices, ensuring accurate and reliable data collection.
- **Lightweight and Fast**: Optimized for performance, minimizing resource usage while delivering results quickly.

## Installation
To set up the Network Interface Utilization Monitoring tool, follow these steps:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/NetFreak85/Network-Interface-Utilization-Monitoring.git
   cd Network-Interface-Utilization-Monitoring
   ```

2. **Install Dependencies**:
   Ensure you have Python 3.6 or higher installed. Install the required Python packages using pip:
   ```bash
   pip install -r requirements.txt
   ```
   Note: The `requirements.txt` file should include libraries such as `paramiko` for SSH connections to Cisco devices, `heapq` for priority queue operations, and any other dependencies your tool uses. If not provided, users should check the source code for required libraries.

3. **Configure Device Access**:
   Update the configuration file (e.g., `config.yaml` or equivalent) with the IP addresses, usernames, and passwords for your Cisco NX-OS devices. Ensure SSH access is enabled on the target devices.

## Usage
To run the tool and generate traffic reports:

1. **Basic Command**:
   ```bash
   python monitor.py --config config.yaml
   ```
   This command reads the device configuration from `config.yaml` and starts monitoring interface traffic.

2. **Output Options**:
   - CLI Output: View real-time traffic rankings directly in the terminal.
   - Text File Output: Reports are saved to a specified directory (e.g., `reports/`) as text files for later review.

3. **Example**:
   ```bash
   python monitor.py --config config.yaml --output reports/traffic_report.txt
   ```
   This generates a report file named `traffic_report.txt` in the `reports/` directory.

4. **Additional Options**:
   Run `python monitor.py --help` for a full list of command-line arguments, such as filtering specific interfaces or setting polling intervals.

## Contributing
Contributions are welcome! To contribute to the project:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature/your-feature-name`).
3. Make your changes and commit them (`git commit -m "Add your feature"`).
4. Push to your branch (`git push origin feature/your-feature-name`).
5. Open a pull request on GitHub.

Please ensure your code follows the project's coding standards and includes appropriate tests. For feature requests or bug reports, open an issue on the [GitHub Issues page](https://github.com/NetFreak85/Network-Interface-Utilization-Monitoring/issues).

## License
This project is licensed under the MIT License. See the [LICENSE](https://github.com/NetFreak85/Network-Interface-Utilization-Monitoring/blob/main/LICENSE) file for details.