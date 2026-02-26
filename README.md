# Network-Update-Automation-Telegram-Bot-Integration
📌 Overview
This project automates network status updates and delivers them to stakeholders via a Telegram bot.
Data is collected from a server, transformed using Power Query, and distributed automatically to improve speed, accuracy, and visibility.
 
🎯 Business Use Case
•	Automated network update reporting
•	Faster communication during incidents and status changes
•	Reduced manual monitoring and reporting effort
•	Controlled information sharing using Excel-based access control

🔄 End-to-End Workflow
1.	UiPath collects network data from the server
2.	Data is stored in Excel as an intermediate source
3.	Power Query cleans and transforms the data
4.	Python script reads transformed Excel data
5.	Updates are sent automatically to Telegram via a bot
6.	Excel-based access control determines who receives updates
 
🛠 Tools & Technologies
•	UiPath – Automated data extraction from server
•	Power Query – Data transformation and cleansing
•	Excel – Data storage and user access control
•	Python – Telegram bot integration and automation
 
⚙️ Key Features
•	Automated server data collection
•	Reusable Power Query transformation logic
•	Real-time Telegram notifications
•	Role-based access control using Excel
•	Easy maintenance without database dependency
 
📂 Repository Structure
Network-Update-Telegram-Bot/
│
├── README.md
├── data/
│   ├── sample_network_data.xlsx
│   └── access_control.xlsx
│
├── power_query/
│   └── transformation_steps.md
│
├── uipath/
│   └── workflow_overview.md
│
├── python/
│   └── telegram_bot.py
│
└── docs/
    └── solution_architecture.md
 
📊 Access Control Logic (Excel-Based)
The access_control.xlsx file contains:
•	User name
•	Telegram ID
•	Role / permission level
•	Subscription status
The Python script validates permissions before sending updates.

🚀 Outcome
This solution enables:
•	Near real-time network updates via Telegram
•	Secure, permission-based message delivery
•	Improved operational visibility
•	Reduced manual reporting effort

