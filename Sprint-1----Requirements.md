Sprint 1 should last ~2 weeks, from January 6th-January 20th. 
During this time the below features should be implemented, server setup, and first version deployed.

# Functional Requirements
1. User Profiles
 1. Authentication
 2. Account name will be the ESO Account name
 3. Characters
    1. Each profile will have many characters
    2. Characters will have a level, class, and an optional field to describe build
 4. Profiles will have a "known-by" optional field, which is the name the user goes by
 5. Profiles will have an avatar picture
2. Forum
 1. Each forum will have multiple topics
 2. Each topic will have multiple posts
 3. Forum Moderators
    1. Forum moderators will be able to delete posts
 4. Forum users
    1. Will be able to post topics to forums
    2. Will be able to post posts to topics
    3. Will be able to update/delete their posts
3. Static content pages
 1. Home page; the home page will contain the guild name, objective, and contact information
 2. Server information; the server information page will contain links to other services, such as Discord


# Non-functional Requirements

1. Security
 1. Passwords must be hashed and salted
 2. Access to anything except home page should be restricted to authenticated users
2. Response time
 1. No page should take longer than 200ms to render on the production server
 2. Client-side pages must be rendered in less than 200ms; anything longer must display a loading icon