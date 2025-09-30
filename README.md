# MQTT_CSHARP-_SERVICEAND_SQL

# MQTT Windows Service

This repository contains a **C# Windows Service** that connects to a SQL Server database, retrieves the latest value from a table, and publishes it to an MQTT broker at regular intervals.

---

## 🚀 Features
- Runs as a Windows Service (auto-start on boot if configured).  
- Connects to SQL Server and fetches the last value from a specified table.  
- Publishes values to an MQTT topic (configurable).  
- Lightweight and reliable background service.  

---

## ⚙️ Requirements
- Windows 10/11  
- .NET Framework 4.7.2 (or higher)  
- SQL Server (with a table that stores values, e.g. `Test(ID, VAL)`)  
- MQTT Broker (e.g., Mosquitto, HiveMQ, EMQX, or local broker)  

---

## 📂 Project Overview
