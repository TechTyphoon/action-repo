# Action Repo

This repository is used as the **action source** for the RepoPulse webhook integration system.

GitHub webhooks are configured on this repo to send Push, Pull Request, and Merge events to the [webhook-repo](https://github.com/TechTyphoon/webhook-repo) receiver.

## Purpose

- Trigger webhook events by pushing code, creating pull requests, or merging branches.
- The webhook receiver (Flask app) captures these events and displays them on a real-time dashboard.
