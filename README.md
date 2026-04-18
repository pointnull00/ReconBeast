# ReconBeast v7 🚀 
**A modular, high-performance reconnaissance framework for 2026 Bug Bounty hunting.**

ReconBeast automates the heavy lifting of asset discovery, deep JavaScript mining, and sensitive data extraction, allowing you to focus on finding vulnerabilities.

## ✨ Key Features
- **Deep JS Analysis**: Integrated `xnLinkFinder` (v8.2) & `jsluice` for mapping hidden endpoints.
- **Quantum Target Selection**: Uses a custom Python utility to pick targets based on real-time quantum entropy.
- **Active & Passive Discovery**: Combines archive fetching (`gau`/`waymore`) with active DNS brute-forcing.
- **Smart Filtering**: Automatically highlights AWS keys, Firebase URLs, and vulnerable parameters (SSRF/LFI).

## 🛠️ Installation
```bash
# Clone the repository
git clone [https://github.com/yourusername/ReconBeast.git](https://github.com/yourusername/ReconBeast.git)
cd ReconBeast

# Run the installer (Sets up Go & Python tools)
chmod +x install.sh
./install.sh
