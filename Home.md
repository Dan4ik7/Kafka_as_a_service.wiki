Kafka as a Service - Wiki
Overview
This project provides an Ansible-based solution for deploying Apache Kafka and Zookeeper as systemd services on Linux. It automates setup, configuration, and validation for a production-ready, highly available Kafka cluster.

Prerequisites
System Requirements:

Ubuntu 18.04+ / CentOS 7+ / RHEL 7+
2GB+ RAM per node (4GB recommended)
20GB+ free space per node
Network connectivity on ports 2181, 2888, 3888, 9092
Software Dependencies:

Ansible 2.18+
Python 3.6+
Java 8+ (auto-installed)
Passwordless SSH between control and target nodes
Network Configuration
Service	Port	Description
Zookeeper	2181	Client connections
Zookeeper	2888	Peer communication
Zookeeper	3888	Leader election
Kafka	9092	Client connections
Installation Steps
Clone the Repository


git clone <repository-url>cd ansible-kafka
Configure Inventory

Edit inventory/production/hosts with your target nodes.
Configure Variables

Update all.yaml with your environment details.
Deploy the Cluster


ansible-playbook -i inventory/production/hosts site.yaml
Configuration Highlights
Broker IDs: Auto-assigned based on inventory order.
Replication Factor: Set dynamically (max 3).
Min ISR: Calculated for availability.
Zookeeper Ensemble: Dynamic server list.
Host Resolution: /etc/hosts managed automatically.
Usage
Check Cluster Status


echo "stat" | nc zookeeper1 2181echo "ls /kafka/brokers/ids" | /opt/kafka/bin/kafka-run-class.sh org.apache.zookeeper.ZooKeeperMain -server zookeeper1:2181
Topic Management


/opt/kafka/bin/kafka-topics.sh --create --zookeeper zookeeper1:2181,zookeeper2:2181,zookeeper3:2181/kafka --replication-factor 3 --partitions 3 --topic my-topic/opt/kafka/bin/kafka-topics.sh --list --zookeeper zookeeper1:2181,zookeeper2:2181,zookeeper3:2181/kafka/opt/kafka/bin/kafka-topics.sh --describe --zookeeper zookeeper1:2181,zookeeper2:2181,zookeeper3:2181/kafka --topic my-topic
Produce/Consume Messages


echo "Hello Kafka" | /opt/kafka/bin/kafka-console-producer.sh --broker-list kafka1:9092,kafka2:9092,kafka3:9092 --topic my-topic/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server kafka1:9092,kafka2:9092,kafka3:9092 --topic my-topic --from-beginning
Service Management


sudo systemctl status zookeepersudo systemctl restart kafka
Troubleshooting
NOT_LEADER_FOR_PARTITION: Wait for ISR sync or restart brokers.
Zookeeper Connection Issues: Check myid files and cluster config.
Hostname Resolution: Ensure /etc/hosts is correct.
Project Structure

ansible-kafka/├── README.md├── site.yaml├── inventory/│   └── production/│       └── hosts├── group_vars/│   └── all.yaml├── roles/│   ├── common/│   ├── java/│   ├── kafka/│   └── zookeeper/└── logs/
Contributing
Fork the repo, create a feature branch, commit, push, and open a PR.
Follow Ansible best practices and update documentation for new features.
Support
Open a GitHub issue for help.
See the Wiki for more documentation.
Use GitHub Discussions for questions.