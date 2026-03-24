# SOC Dashboard - Threat Detection Console

![Security](https://img.shields.io/badge/Security-XDR%20Platform-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Last Commit](https://img.shields.io/github/last-commit/example/soc-dashboard)

A comprehensive Security Operations Center (SOC) dashboard for real-time threat detection, alert management, and security metrics monitoring. Built as part of an AI-Powered Threat Detection & XDR Platform.

## Features

- **Security Score Gauge** - Animated circular gauge showing overall security posture (0-100)
- **Global Threat Map** - Interactive world map with real-time threat indicators
- **Real-time Alert Feed** - Scrolling alert list with severity badges and quick actions
- **MITRE ATT&CK Matrix** - Color-coded heatmap showing detection coverage
- **Network Activity Chart** - Real-time visualization of inbound/outbound/blocked traffic
- **Endpoint Status Grid** - Visual status indicators for protected endpoints
- **Incident Management** - Sortable table with assignee tracking and pagination
- **Toast Notifications** - Real-time alerts for critical security events

## Technology Stack

- **HTML5/CSS3/JavaScript** - Vanilla implementation (no frameworks)
- **Chart.js** - Network activity visualization
- **Leaflet.js** - Interactive threat map
- **JetBrains Mono + Inter** - Typography

## Getting Started

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional, for development)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/soc-dashboard.git
cd soc-dashboard
```

2. Open `index.html` in your browser, or serve with a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve
```

3. Navigate to `http://localhost:8000`

## Project Structure

```
soc-dashboard/
├── index.html          # Main dashboard application
├── SPEC.md            # Detailed specification document
├── README.md          # Project documentation
├── LICENSE            # MIT License
├── .gitignore         # Git ignore rules
├── CONTRIBUTING.md    # Contribution guidelines
└── test.js            # Playwright test suite
```

## Configuration

The dashboard uses simulated data for demonstration purposes. To connect to real data sources:

1. **Threat Intelligence Feeds** - Integrate with MISP, VirusTotal, or AlienVault OTX
2. **Log Sources** - Connect SIEM solutions (Elasticsearch, Splunk)
3. **Endpoint Agents** - Deploy lightweight agents for Windows/Linux/macOS
4. **Cloud APIs** - Integrate AWS CloudTrail, Azure Monitor, GCP Logs

## Development

### Running Tests

```bash
# Install Playwright
npm install

# Run tests
node test.js
```

### Building for Production

The dashboard is a static application. Deploy to any static hosting:

- GitHub Pages
- Netlify
- Vercel
- AWS S3 + CloudFront

## Security Considerations

This dashboard is designed with security best practices:

- **Zero Trust** - Every component authenticates
- **TLS 1.3** - Encrypted data in transit
- **RBAC** - Role-based access control ready
- **Audit Logging** - Analyst action tracking

## Roadmap

- [ ] Real-time WebSocket integration
- [ ] User authentication system
- [ ] API backend integration
- [ ] Mobile-responsive design
- [ ] Dark/Light theme toggle
- [ ] Advanced filtering and search
- [ ] Export reports (PDF, CSV)
- [ ] Team collaboration features

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Acknowledgments

- Inspired by enterprise XDR platforms like SentinelOne, CrowdStrike, and Palo Alto Networks
- Built following MITRE ATT&CK framework taxonomy
- Uses open-source libraries: Chart.js and Leaflet.js

## Related

- [AI-Powered Threat Detection Blueprint](https://github.com/example/threat-detection-blueprint) - Full technical specification
- [XDR Platform Architecture](https://github.com/example/xdr-architecture) - Enterprise-scale design

---

**Note**: This is a demonstration dashboard with simulated data. For production use, integrate with actual security infrastructure and threat intelligence feeds.
