```
package main

import (
	"fmt"
	"os"
)

func main() {
	readmeContent := `# Advanced Go DoS Lab Script
![Go Version](https://img.shields.io/badge/Go-1.20-blue)
```
## ⚠ Disclaimer
This script is for **authorized lab testing only** usin Kali Linux. Do **not** use it on public servers or systems you do not own — it is illegal and can cause serious damage.

## Introduction
This Go script simulates a Denial-of-Service (DoS) attack in a **controlled lab environment**. It is intended for educational purposes to demonstrate how servers handle high traffic and large payloads.

The script uses **TCP connections** to send configurable data payloads to a target server and can run multiple concurrent threads to simulate high load.

## Purpose
- **Educational Use:** Teach students or researchers how servers respond under stress.
- **Lab Testing:** Safely test resource limits (CPU, memory, network) of lab servers.
- **Understanding DoS Attacks:** Visualize server slowdown caused by multiple connections and large data payloads.

## Features
- Configurable **target IP and port**
- Customizable **payload size** (e.g., 10 MB per request)
- Multiple **concurrent threads** (goroutines)
- Automatic reconnect on failed connections
- Runs entirely in Go, no external dependencies

## Requirements
- Go 1.20+ installed
- Lab server or virtual machine for testing

## Configuration
Open ``` dos_attack.go ``` and edit the configuration section at the top:

``` go
targetIP := "192.168.1.10"   // Target server IP
targetPort := "80"           // Target server port
payloadSizeMB := 10           // Payload per request in MB
concurrentThreads := 5        // Number of goroutines
```

## Usage
1. Open a terminal and navigate to the folder containing ``` dos_attack.go ```.
2. Run directly:
```bash
go run dos_attack.go
```
3. Or build a binary first:
``` bash
go build dos_attack.go
./dos_attack 
```

by @sokpheng001