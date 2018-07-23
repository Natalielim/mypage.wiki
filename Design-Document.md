# Personal
Personal is a web app that allows users to upload any of their own content without the likes, followers, and pressure that social media brings.

## Audience
Anyone who would like to create their own cultivated page of content without the likes, followers, and pressure that social media brings. Content can include images, aesthetic colors, paragraphs, or even links to things they like.
​
## Experience
A user opens the web app and they see a welcome page where they can create their own account. They can then navigate to their own personal page where they can upload images or create text snippets which can be posted.

# Technical

## Models
Users
Posts
​
## Views
Home 
Log In
New User
Personal Page
New Post 
​
## Routes
Home
- GET `/`

Personal Page
- GET `/: user id`

New Post 
- GET `/new`
- POST `/: post id`

## Other
- Mongo Database
- Express
- Bootstrap
​
# Milestones
## Week 4 - Usable Build
- Setup Database
- Connect CSS and Bootstrap
- Optimize routes for:
     - New Users
     - New Posts
     - User Page

## Week 5 - Finish Features
- Create landing page
- Order the personal page
- Format with CSS and Bootstrap
​
## Week 6 - Polish
- Format pages (make them centered and balanced)
- Try to break it
- Connect to domain and server

## If there's time
- Create a feed with content from other users
- Add a search feature
- Create pages for each individual post