# Secure Web Portal with Real-Time Telegram Brute-Force Alerting

A Python-based defensive cybersecurity application that pairs a live Flask web framework with an automated alert system. The application monitors authentication attempts on the fly, blocks brute-force network attacks, and notifies administrators dynamically via Telegram webhooks.

## 🛠️ How it Works (The Architecture)

Instead of just checking passwords, this application acts as a miniature Intrusion Detection System (IDS). 

1. **User Login:** A user visits the website and submits a username and password.
2. **State Tracking Matrix:** The backend Python server captures the user's IP address and tracks how many times that specific IP has failed to log in.
3. **Automated Defense:** If the failure count reaches the limit (3 strikes), the server updates its state and instantly bans that IP address, returning an `HTTP 403 Access Denied` page.
4. **API Integration:** At the exact moment of the ban, the script uses the `requests` library to fire a background network payload over the internet to the Telegram Bot API, alerting the system administrator on their phone.

## 🚀 Key Features
- **Dynamic Rate Limiting:** Automatically counts and tracks failed logins per individual IP address.
- **Active Edge Blocking:** Permanently blocks the attacker from viewing the login form once the threshold is crossed.
- **Instant Cloud Alerting:** Integrated directly with Telegram API for real-time security alerts.
- **Clean User Interface:** Built using HTML5 and custom CSS3 for a responsive visual presentation.

## 📦 Prerequisites & Installation

This project is built to run on Kali Linux (or any Linux environment equipped with Python 3).

1. Install the required Python libraries:
```bash
pip install flask requests --break-system-packages
