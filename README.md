# 🏠 HLRES – Online Real Estate Solutions Platform

HLRES is an online real estate platform for Highline Residential, a New York City real estate brokerage. The platform supports property discovery, listing search, agent workflows, market data access, and real estate operations through a web-based solution.

## 🌟 Project Overview

HLRES is designed to help users search real estate listings while supporting agents with listing data, search tools, workflow management, and market-level information.

As a **Python Developer**, I contributed to backend development, search functionality, database handling, frontend template updates, monitoring, and cloud-based application support.

The project involved working with Django-based backend logic, PostgreSQL database operations, Elasticsearch-powered search, Jinja templates, JavaScript/CSS updates, AWS deployment support, Kibana monitoring, and Sentry error tracking.

## 🔗 Live Project

https://www.hlres.com/

## 👨‍💻 My Role

**Python Developer**

## 🛠️ Tech Stack

### Backend

* Python
* Django
* Jinja Templates

### Frontend

* JavaScript
* CSS
* HTML Templates

### Database & Search

* PostgreSQL
* Elasticsearch

### Cloud & Monitoring

* AWS
* Kibana
* Sentry

## ✨ Key Features

* Real estate listing search
* Property rental and sales listing workflows
* Agent-focused listing management support
* Advanced search and filtering functionality
* Market and listing data access
* Django-based backend architecture
* PostgreSQL-backed structured data handling
* Elasticsearch-powered search performance
* Jinja-based server-rendered templates
* JavaScript and CSS-based frontend improvements
* Error monitoring using Sentry
* Log and system monitoring using Kibana
* AWS-based hosting and deployment support

## 💼 My Contributions

* Worked on backend development using Python and Django.
* Supported real estate listing search and data-driven workflows.
* Worked with PostgreSQL for property, user, and listing-related data handling.
* Used Elasticsearch to support faster and more flexible listing search.
* Updated Jinja templates for server-rendered frontend views.
* Worked with JavaScript and CSS to improve frontend behavior and UI consistency.
* Supported debugging and issue tracking using Sentry.
* Used Kibana for log monitoring and production issue analysis.
* Helped maintain backend reliability and improve application stability.
* Supported deployment and cloud-based application operations using AWS.

## 📈 Project Impact

Supported a real estate platform that improves property discovery, listing search, agent productivity, monitoring, and data access for online real estate operations.

## 🧩 Architecture Overview

The platform follows a Django-based web architecture with PostgreSQL for structured data, Elasticsearch for search functionality, Jinja templates for server-rendered views, and monitoring through Kibana and Sentry.

```text
User Interface
HTML / CSS / JavaScript / Jinja Templates
   |
   v
Django Application
Python Backend
   |
   |---- PostgreSQL
   |---- Elasticsearch
   |---- Sentry
   |---- Kibana
   |
   v
Cloud Deployment
AWS
```

## 📁 Suggested Folder Structure

```text
hlres/
│
├── app/
│   ├── models/
│   ├── views/
│   ├── templates/
│   ├── static/
│   └── urls.py
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── static/
│   ├── css/
│   └── js/
│
├── templates/
│
├── requirements.txt
├── manage.py
├── .env.example
└── README.md
```

## 🔐 Environment Variables

Create a `.env` file and configure the required environment variables.

```env
DJANGO_SECRET_KEY=
DJANGO_DEBUG=
DATABASE_URL=

POSTGRES_DB=
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_HOST=
POSTGRES_PORT=

ELASTICSEARCH_HOST=
ELASTICSEARCH_USERNAME=
ELASTICSEARCH_PASSWORD=

SENTRY_DSN=

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
```

## ⚙️ Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/hlres.git
cd hlres
```

### 2. Create virtual environment

```bash
python -m venv venv
source venv/bin/activate
```

For Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
cp .env.example .env
```

Update the `.env` file with database, Elasticsearch, AWS, and Sentry credentials.

### 5. Run database migrations

```bash
python manage.py migrate
```

### 6. Start development server

```bash
python manage.py runserver
```

## 🔎 Search Functionality

Elasticsearch was used to support efficient listing search and filtering. This improves the user experience when working with large volumes of real estate data and helps users find relevant listings more quickly.

## 📊 Monitoring & Debugging

### Sentry

Used for error tracking, exception monitoring, and debugging production issues.

### Kibana

Used for analyzing logs, monitoring system behavior, and investigating application-level issues.

## ☁️ Deployment

The application was supported in a cloud-based environment using AWS. The deployment workflow involved maintaining backend services, environment configuration, monitoring tools, and production issue debugging.

Recommended production setup:

```text
AWS
Django
PostgreSQL
Elasticsearch
Sentry
Kibana
Static Files
Jinja Templates
```

## 🖼️ Screenshots

Add project screenshots here:

```markdown
![Homepage](./screenshots/homepage.png)
![Listing Search](./screenshots/listing-search.png)
![Property Details](./screenshots/property-details.png)
![Agent Dashboard](./screenshots/agent-dashboard.png)
```

## 📚 What I Learned

* Building and maintaining Django-based real estate web applications
* Working with PostgreSQL for structured listing and user data
* Improving search workflows using Elasticsearch
* Debugging production issues using Sentry
* Monitoring logs and application behavior using Kibana
* Updating Jinja templates with JavaScript and CSS
* Supporting cloud-based deployment workflows on AWS
* Working on a real-world platform with business-critical listing data

## 🏷️ Project Category

Real Estate Technology / Property Listing Platform / Django Web Application

## 🧠 Project Headline

HLRES – Online Real Estate Listing and Agent Workflow Platform

## 📝 Short Description

HLRES is a Django-based real estate platform that supports property listing search, agent workflows, market data access, and online real estate operations for Highline Residential.

## 🎯 One-Line Impact

Supported a real estate platform that improves property discovery, listing search, monitoring, and agent productivity through Django, PostgreSQL, Elasticsearch, AWS, Kibana, and Sentry.

## 👤 Author

**Rehman Ali**
Python Developer
Frankfurt am Main, Germany

* LinkedIn: https://www.linkedin.com/in/rehman-ali-a62276260/
* GitHub: https://github.com/Rehmanali123890
* Email: [rehmandev123@gmail.com](mailto:rehmandev123@gmail.com)

## ⚠️ Disclaimer

This README is prepared for portfolio and professional presentation purposes. Sensitive credentials, private source code, production secrets, internal business logic, and client-specific data should not be committed to the public repository.
