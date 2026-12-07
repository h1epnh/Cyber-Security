# Cyber-Security

A collection of cybersecurity tools, frameworks, and research projects.

## 📁 Repository Structure

| Directory | Description |
|-----------|-------------|
| **CVE** | Vulnerability research and proof-of-concepts. Currently contains CVE-2026-111497: Node.js Brotli decoder out-of-bounds heap write → RCE (Node2Shell vulnerability) |
| **Mobile-Security-Framework-MobSF** | Mobile Security Framework - comprehensive mobile security testing platform for Android, iOS, and Windows apps |
| **github-dorks** | GitHub search dorks for security research, vulnerability discovery, and finding exposed data |
| **maigret** | Username enumeration across 300+ social networks and online services |
| **sherlock** | Social media username profiling across multiple platforms |
| **Tools** | Security testing tools and skills archive (note: uppercase 'T'), including: |
| | - archify - AI-powered architecture diagram generation skill |
| | - various security scanning and analysis tools |

## 🛠️ Featured Projects

### CVE-2026-111497 - Node2Shell
**Node.js Brotli decoder out-of-bounds heap write → unauthenticated RCE**

- **Affected**: Node.js bundling Brotli 1.0.3 – 1.2.0 (Node 24.x ≤ 24.22.0)
- **Impact**: Unauthenticated remote code execution as Node service account
- **PoC**: Two-request attack dropping reverse shell
- **Mitigation**: Upgrade Node.js to 22.23.4 / 24.22.1 / 26.12.1 or later

### MobSF - Mobile Security Framework
- Static and dynamic mobile analysis
- Malware detection
- Privacy analysis
- Supply chain security

### Sherlock & Maigret
- Username enumeration and profiling
- Cross-platform social media analysis
- Open-source intelligence (OSINT)

### GitHub Dorks
- Targeted search queries for vulnerability discovery
- Exposed database detection
- Security misconfiguration findings

## 🚀 Getting Started

### CVE-2026-111497 Lab
```bash
# Build and run the vulnerable Express app
cd CVE/CVE-2026-111497
docker build -t cve-2026-111497 .
docker run -d --name cve-2026-111497 -p 3000:3000 cve-2026-111497

# Health check
docker exec cve-2026-111497 sh -c 'curl -s localhost:3000/health'

# Run the PoC exploit (requires callback IP)
python3 PoC/exploit.py 172.17.0.2:3000/
```

### MobSF
```bash
# Refer to MobSF's own README for setup instructions
cd Mobile-Security-Framework-MobSF
```

### Sherlock & Maigret
```bash
# Refer to individual project READMEs
cd sherlock
cd maigret
```

## 📦 Tools Archive

The `Tools` directory contains various security utilities, including the recently cloned **archify** skill for architecture diagram generation and other security analysis tools.

## 🔍 Usage

Each project has its own setup and usage instructions. See the individual directory README files for detailed guidance.

---

**Note**: This is a curated collection of cybersecurity tools for research and testing purposes. Please use responsibly and in accordance with applicable laws and regulations.