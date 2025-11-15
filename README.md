# Webcard-Personal-Portfolio-Builder
Webcard is a lightweight web platform that allows users to create and publish their own online portfolio, homepage, or CV using customizable templates. It is designed to be simple, flexible, and visually appealing — ideal for developers, designers, freelancers, students, and anyone who wants a clean personal page online.

Webcard will be hosted under:

https://auravisual.dk/webcard


Users can publish their personal page at a unique URL such as:

https://auravisual.dk/webcard/andrea

🎯 Purpose

The goal of Webcard is to make it easy for anyone to:

Build a personal homepage without writing code

Use modern HTML/CSS templates created by admins

Store user content separately from design (template + JSON data)

Publish a clean, elegant personal webpage in seconds

Webcard serves as a lightweight alternative to full personal websites, Linktree, or online CV builders.

🧩 Roles & Permissions

Webcard includes three permission levels:

👑 Admin

Admins manage all system-wide templates.

Can:

Create new base templates (HTML + CSS)

Edit existing templates

Delete templates

Optionally manage users

View all user profiles

Cannot:

Edit personal pages unless intentionally doing so

👤 Authenticated User

Users build and maintain their own Webcard.

Can:

Choose one of the available base templates

Fill in personal information (bio, image, skills, links, etc.)

Save personal content as structured JSON

Publish their Webcard at a unique public URL

Update their content at any time

Switch templates without losing their data

Cannot:

Edit or create base templates

Modify other users' content

👀 Visitor

Visitors can view any public Webcard.

Can:

Open public pages

See the rendered template + user content

Cannot:

Edit anything

Access the editor

Browse without a direct URL

🧱 System Structure

Webcard separates template design from user content.

🧱 Template Base (Admin Only)

Each template includes:

Template name

Description

HTML file

Optional CSS file

JSON schema defining expected fields

Template database structure:

template_id | name | description | html_filename | css_filename | data_schema_json

Admin routes
/webcard/admin/templates
/webcard/admin/templates/new
/webcard/admin/templates/<id>/edit
/webcard/admin/templates/<id>/delete

🧱 User Editor (Authenticated Users)

Users combine:

Template + Personal JSON data

User routes
/webcard/dashboard/editor
/webcard/dashboard/template/select
/webcard/dashboard/homepage/save

🧱 Public Page Rendering

Every Webcard is publicly accessible at:

/webcard/<slug>


Internal flow:

Load the selected template

Load the user’s JSON data

Inject JSON values into the template

Render the final HTML

🗄 Database Models
User
id
username
email
password_hash
is_admin

TemplateBase
id
name
description
html_filename
css_filename
data_schema_json

Homepage
id
user_id
template_id
slug
content_json
last_updated

🚀 Technical Stack

Flask backend

Jinja2 template rendering

SQLAlchemy ORM

SQLite (development) / PostgreSQL (production)

HTML/CSS template packs

JSON user content

Hosted on auravisual.dk

🗺 Roadmap

 MVP implementation

 Admin template management

 User editor and content manager

 JSON schema validation

 Public profile rendering engine

 Slug manager

 File storage for user photos

 Production deployment
