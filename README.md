# sig.conf Configuration Updater (Shell Script)

## Overview

This project contains a Bash shell script that updates a single line in a configuration file (`sig.conf`) based on validated user input.

The script interactively asks the user to select:
- Component name
- Scale
- View type
- Count (single digit)

Only allowed values can be selected, and only **one line** in the configuration file is modified at a time.

---

## Problem Statement

Write a shell script to update values in a configuration file (`sig.conf`) according to user input, with the following conditions:

- Inputs must be restricted to predefined options
- Inputs must be validated
- Only one line of the configuration file should be altered at a time

---

## Configuration File Format

Each line in `sig.conf` follows this format:

<view> ; <scale> ; <component> ; ETL ; vdopia-etl=<count>


### View Mapping

| User Input | Stored Value |
|----------|-------------|
| Auction  | vdopiasample |
| Bid      | vdopiasample-bid |

---

## Script Features

- Menu-driven input using `case`
- Strict input validation
- Prevents invalid or unexpected values
- Updates only one specific line using `sed`
- Clean and readable Bash scripting logic

---

## How to Run

### 1. Clone the repository
```bash
git clone <repository-url>
cd <repository-name>

###2. Create or verify sig.conf
nano sig.conf


Example content:

vdopiasample ; MID ; JOINER ; ETL ; vdopia-etl=5
vdopiasample-bid ; LOW ; VALIDATOR ; ETL ; vdopia-etl=2

###3. Make the script executable
chmod +x update_sig.sh

###4. Run the script
./update_sig.sh


The script will update one predefined line in sig.conf.
