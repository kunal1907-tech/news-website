📋 Overview

The Daily Global News Report Page displays recent articles with titles, authors, dates, and images.
It’s a lightweight and static-friendly version of a news website — designed for fast setup and easy customization.

news_project/
│
├── news.php          → Main page that displays all news articles
├── news.json         → JSON file containing article data
├── readme.php        → PHP-based documentation (optional)
├── README.md         → This documentation file
└── assets/           → Optional folder for images, CSS, JS files
The file news.json stores all your news articles in structured JSON format.

The news.php script reads this file using PHP’s file_get_contents() and json_decode() functions.

Each article (title, author, image, content) is dynamically displayed using HTML + embedded PHP.

It includes a related stories sidebar and a responsive layout built with pure CSS.

⚙️ Installation & Setup
1️⃣ Requirements

Before running the project, make sure you have:

XAMPP
 / WAMP
 / Laragon

PHP 7.4 or higher

A web browser (Chrome, Edge, Firefox, etc.)

2️⃣ Installation Steps

Download or Clone this repository:

git clone https://github.com/your-username/news_project.git


Move the project folder to your local web server directory:

C:\xampp\htdocs\news_project\


Start Apache using your XAMPP or WAMP Control Panel.

Open in Browser:

http://localhost/news_project/news.php

🧠 How It Works

The file news.json stores all your news articles in structured JSON format.

The news.php script reads this file using PHP’s file_get_contents() and json_decode() functions.

Each article (title, author, image, content) is dynamically displayed using HTML + embedded PHP.

It includes a related stories sidebar and a responsive layout built with pure CSS.

📰 Sample news.json Format
[
  {
    "title": "Global Summit 2025: Leaders Call for Climate Action",
    "author": "Priya Das",
    "date": "2025-10-22",
    "image": "https://images.unsplash.com/photo-1605379399642-870262d3d051",
    "content": "World leaders gathered at the Global Summit 2025 to discuss urgent steps for climate change mitigation..."
  },
  {
    "title": "Tech Startups Drive AI Innovation in India",
    "author": "Kunal Majumder",
    "date": "2025-10-21",
    "image": "https://images.unsplash.com/photo-1518770660439-4636190af475",
    "content": "A new wave of AI-based startups is transforming industries across India, creating opportunities and challenges alike..."
  }
]

🧩 Features

✅ Dynamic content loading (via JSON or database)
✅ Clean and modern responsive layout
✅ Sidebar for related stories
✅ Easy to modify and extend
✅ No frameworks — 100% HTML, CSS, PHP

🧰 Technologies Used
Technology	Purpose
PHP	Backend logic & dynamic data rendering
HTML5	Page structure and content layout
CSS3	Styling and responsiveness
JSON	Lightweight data storage format
🧠 Customization

To personalize your news site:

✏️ Edit news.json to add or remove articles

🎨 Modify styles inside the <style> section of news.php

🖼️ Replace image URLs with your own hosted or local images

📬 Add newsletter form or contact section in the sidebar

🚀 Optional Future Upgrades

You can expand this basic project into a full CMS-like application:

Connect to a MySQL database for storing news dynamically

Create an admin panel for posting or editing articles
