# cloudX-proxy Wiki

Welcome to the comprehensive guide for cloudX-proxy - your gateway to seamless VSCode connections with EC2 instances via AWS Systems Manager.

## 🚀 What is cloudX-proxy?

cloudX-proxy is a cross-platform SSH proxy tool that enables secure, seamless connections from VSCode to CloudX/Cloud9 EC2 instances using AWS Systems Manager Session Manager. It eliminates the need for:

- Direct SSH access or public IP addresses
- Manual SSH key management across instances  
- Complex VPN setups or bastion hosts
- Exposing SSH ports to the internet

## ✨ Key Features

- **🔄 Automatic Instance Management**: Starts stopped instances automatically
- **🔐 Dynamic SSH Key Distribution**: Uses EC2 Instance Connect for temporary key authorization
- **🌐 Secure Tunneling**: All connections through AWS Systems Manager (no open ports)
- **🖥️ Cross-Platform**: Works on Windows, macOS, and Linux
- **🔒 1Password Integration**: Secure SSH key management with 1Password vaults
- **⚡ VSCode Ready**: Optimized for VSCode Remote SSH extension

## 📚 Navigation

### Getting Started
- [[Installation Guide]] - Step-by-step setup instructions
- [[Quick Start]] - TL;DR for experienced users
- [[Prerequisites]] - What you need before starting

### Configuration & Usage
- [[Setup Command]] - Complete setup process walkthrough
- [[VSCode Configuration]] - Configuring VSCode for optimal experience
- [[SSH Configuration]] - Understanding the three-tier SSH setup
- [[1Password Integration]] - Secure key management with 1Password

### Advanced Topics  
- [[Connection Flow]] - How connections work under the hood
- [[Security Model]] - AWS and SSH security architecture
- [[AWS Permissions]] - IAM setup and requirements
- [[Command Reference]] - Complete CLI reference

### Help & Troubleshooting
- [[Troubleshooting Guide]] - Common issues and solutions
- [[Diagnostic Commands]] - Tools for debugging problems
- [[FAQ]] - Frequently asked questions
- [[Best Practices]] - Recommended usage patterns

## 🆘 Need Help?

- **Issues**: Report bugs or request features on [GitHub Issues](https://github.com/easytocloud/cloudX-proxy/issues)
- **Discussions**: Join the community discussion on [GitHub Discussions](https://github.com/easytocloud/cloudX-proxy/discussions)
- **Documentation**: Browse this wiki for comprehensive guides

## 📈 Project Status

[![PyPI Version](https://img.shields.io/pypi/v/cloudx-proxy.svg)](https://pypi.org/project/cloudx-proxy/)
[![Python Support](https://img.shields.io/pypi/pyversions/cloudx-proxy.svg)](https://pypi.org/project/cloudx-proxy/)
[![Downloads](https://img.shields.io/pypi/dm/cloudx-proxy.svg)](https://pypi.org/project/cloudx-proxy/)
[![License](https://img.shields.io/github/license/easytocloud/cloudX-proxy.svg)](https://github.com/easytocloud/cloudX-proxy/blob/main/LICENSE)

---

*Last updated: September 2025 | Version: 0.8.2+*