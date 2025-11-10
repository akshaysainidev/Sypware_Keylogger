✅ What you did

🧠 What you learned

💡 How it works

📋 Commands used

🤔 Possible interview Q&A

Use this to explain your understanding confidently in interviews.

✅ Project Summary: Python Keylogger (with Daemon Process on Linux)
🚀 Overview

I created a keylogger in Python using:

pyxhook: For keyboard event capturing

logging: To log keystrokes

daemon: To run the script as a background process (daemon)

This project helped me understand how system-level logging works, process daemonization, and interfacing with the OS keyboard input.

🔍 Working & Functionality Breakdown
Step	Component	Purpose / Explanation
1️⃣	pyxhook.HookManager()	Sets up a hook to capture key press events in X11 (Linux GUI).
2️⃣	.KeyDown = callback	Assigns a function to run every time a key is pressed.
3️⃣	_keydown_callback	Logs key presses using logging.debug().
4️⃣	logging.basicConfig(...)	Creates and configures a log file to store captured keys.
5️⃣	.handlers[0].stream	Gets the internal file stream to preserve it during daemonization.
6️⃣	daemon.DaemonContext(...)	Runs the script as a background process (so it’s hidden).
🧠 Key Learnings

How to use hooks to capture user input in Linux environments.

Logging concepts: handlers, streams, log levels, formatting.

Running a Python script as a daemon to hide it from foreground users.

How to identify and kill a background process via terminal.

Security & ethical implications of keyloggers in real systems.

📋 Commands Used
Purpose	Command
Update Kali	sudo apt update
Install Python tools	sudo apt install python3-pip
Install dependencies	pip3 install python-daemon pyxhook python-xlib
Create the script	nano keylogger.py
Run the keylogger	python3 keylogger.py
Check running processes	`ps aux
Kill the keylogger daemon	kill -9 <PID>
View logged keystrokes	cat keyboard_activity.log
Delete log file	rm keyboard_activity.log
