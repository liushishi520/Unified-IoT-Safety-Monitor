# Edge-to-Cloud Industrial Monitor

> 云边端一体化的工业生产环境安全监测系统

## 📋 项目简介

本项目是一个**云边端一体化**的工业环境安全监测系统原型，通过软件模拟实现了完整的物联网数据采集、处理、存储和可视化流程。

### 核心功能

- **端 (Edge)**：模拟传感器数据采集（温度、湿度、燃气、振动、运动、红外、NFC）
- **边 (Edge)**：数据分析、智能告警、紧急响应（燃气超标自动关阀）
- **云 (Cloud)**：MQTT协议数据上报、云端指令接收
- **可视化**：Tkinter桌面GUI + Flask Web仪表盘

### 技术栈

- Python 3.10+
- MQTT (paho-mqtt)
- Flask + SQLite
- Tkinter

## 🚀 快速开始

### 安装依赖
```bash
pip install paho-mqtt flask
