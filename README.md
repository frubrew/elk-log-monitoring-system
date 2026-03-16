# Real-Time Log Monitoring System (ELK Stack)

This project implements a real-time log monitoring pipeline using the ELK stack.

## Architecture

Application Logs → Filebeat → Logstash → Elasticsearch → Kibana

## Tech Stack

- Elasticsearch
- Logstash
- Kibana
- Filebeat
- Docker
- Docker Compose

## Features

- Real-time log ingestion
- Centralized log storage
- Log visualization with Kibana
- Containerized deployment using Docker

## Project Structure

elk-log-monitoring
│
├── docker-compose.yml
├── logstash
│ └── logstash.conf
├── filebeat
│ └── filebeat.yml
└── logs
└── app.log


## Run the Project

Start the ELK stack:
docker-compose up -d


Open Kibana:
http://localhost:5601


## Example Logs
2026-03-16 INFO User login success
2026-03-16 ERROR Payment failed
2026-03-16 WARNING High memory usage


## Use Case

This system helps monitor application logs in real time and detect errors, performance issues, and abnormal system behavior.



