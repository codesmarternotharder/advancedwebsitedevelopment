Good — I have everything I need. Here's the README.md draft:



Backend Web Development — Course Files



These files are shared to accompany a YouTube video series on backend web development using PHP, MySQL, and PDO.

Before You Use These Files



These files will not work out of the box. You need a local development environment set up first. If you found this repo from a video that references server setup, that content is covered in the early weeks of the course.



Local Server Setup

\----------------------------------

This course uses AMPPS as a local server. You can also use XAMPP — the folder structure is the same.



Install AMPPS or XAMPP

\----------------------------------

1. Create a project folder inside the sites directory — for example ampps/sites/advwebdev

2\. Inside that folder create a public folder — this is the folder your local domain will point to

3\. Set up a local DNS record pointing your domain to the public folder

4\. Create an includes folder at the same level as public — not inside it



Folder Structure

\----------------------------------



advwebdev/

├── public/          ← your domain points here

│   ├── index.php

│   ├── assets/

│   │   ├── css/

│   │   ├── images/

│   │   └── js/

└── includes/        ← never accessible to users

&#x20;   ├── config.php

&#x20;   ├── init.php

&#x20;   └── functions/



Key Conventions

\----------------------------------

Files intended for users use dashes in the name. Files never seen by users use underscores.

The includes folder sits outside public intentionally — users cannot access it directly. This is where database credentials and other sensitive configuration live.



Every include file starts with <?php as the very first characters — no spaces, no blank lines before it. The closing PHP tag is intentionally omitted at the end of include files to avoid whitespace errors.

config.php and init.php



/include/config.php

\----------------------------------

defines constants for your environment — paths, site name, site URL, and whether you are in development or live mode. 



/include/init.php

\----------------------------------

requires the config file, starts the session, configures error reporting based on environment, sets the timezone and encoding, and includes any additional function files your application needs.



These two files are covered in detail in the course. The video linked below walks through the full setup.

