# DevOps Monitoring Stack

This project demonstrates a monitoring system using Prometheus, Node Exporter, Grafana and Alertmanager with Telegram alerts.

## Technologies

- Prometheus
- Node Exporter
- Grafana
- Alertmanager
- Telegram Bot

## Architecture

VM2
Node Exporter
|
VM1
Prometheus
|
Alertmanager
|
Telegram Bot Alert

## Alert Example

When Node Exporter stops, Prometheus detects that the node is down and Alertmanager sends a notification to Telegram.
 
