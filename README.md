# MEN Project Kickoff: Idea & Data Brainstorming

## Introduction

It's almost time to build your own full-stack application!

Before we start coding, let's spend some time thinking about what we want to build, who will use it, and what information our application needs to store.

This is a brainstorming exercise. Your answers do not need to be perfect, and you can change your mind during our project planning session.

## Project Requirements

Your application must:

- Use the MEN stack (MongoDB, Express and Node.js) with EJS.
- Start with our `men-auth-template`.
- Include a total of three schemas, including the existing User schema. One of your additional schemas may be embedded.
- Have a relationship between at least one of your additional schemas and the User schema.
- Include full CRUD functionality for at least one of your additional models.
- Perform at least one meaningful database operation involving your other schema. If it is embedded, you can save or read it through its parent model.
- Use the `isSignedIn` middleware to protect routes that require authentication.
- Have a styled, consistent visual theme.

You do not need to write any application code for this exercise.

## 1. Brainstorm Project Ideas

Think about your interests, hobbies, everyday problems, or applications that could be useful to a business or community.

Here are some ideas to get you started, along with examples of information you might store:

- **Job Application Tracker:** Applications and interviews
- **Study Planner:** Courses and study sessions
- **Restaurant Discovery:** Restaurants and reviews
- **Community Events Platform:** Events and registrations
- **Recipe Sharing Platform:** Recipes and ingredients
- **Book Club Platform:** Books and discussions
- **Maintenance Request Portal:** Maintenance requests and comments
- **Travel Planner:** Trips and destinations
- **Freelance Project Manager:** Projects and tasks
- **Fitness Tracker:** Workouts and exercises
- **Small Business Inventory System:** Products and stock movements

Remember that every idea will also include the existing User schema.

Come up with three potential project ideas:

- Idea 1: Car maintenance & tracking app
- Idea 2: Fitness Tracker
- Idea 3: Study Planner

## 2. Choose a Project

**What is your application about?**
Carsat is a personal garage platform where drivers can add their vehicles and track maintenance, repairs, mileage, and service history in one place.
**Who would use your application?**
Daily drivers, car owners with multiple vehicles, and car enthusiasts who want to keep organized service records.

**What problem does your application solve, or what does it help users accomplish?**
Most people lose paper receipts and forget when their last oil change, tire rotation, or inspection happened. Carsat gives users a single digital logbook for every car they own.

**What are three things users should be able to do in your application?**
- Add, edit, and manage their own cars (make, model, year, license plate, mileage, image).
- Log maintenance and service records for each car (title, category, date, mileage at service, cost, notes, completed status).
- View a single car's full details and complete service history.
## 3. Brainstorm Your Data

Think about what your application needs to remember, even after a user closes their browser or signs out.

For example, a maintenance request application might need to remember:

- The title of the request
- A description of the problem
- The location
- When the request was submitted
- Whether the problem has been resolved
- The user who submitted the request

Eventually, these pieces of information will become fields in our database schemas.

### Choosing Data Types

As you brainstorm, consider what type of information each field will store.

- **String:** Text, such as a title, description, address or image URL.
- **Number:** A price, quantity, rating or stock count.
- **Boolean:** Information that has two possible states, such as whether a task is completed (true or false).
- **Date:** An appointment date, deadline or submission date.
- **Array:** A list of information, such as tags, ingredients or favorite items.
- **ObjectId:** An ID that can reference another document, such as the user who created a post.
- **Embedded schema:** Information stored inside another document, such as comments inside a maintenance request.

### What about information with limited choices?

Sometimes we want a field to accept only certain values.

For example, a maintenance request might have a status of:

- Pending
- In Progress
- Resolved

Mongoose allows us to limit the accepted values of a String or Number field using something called `enum`.

You don't need to know how to write an `enum` yet. Just consider whether any of your fields should have a limited set of possible values.

### Your First Additional Schema

**What details do you need to store?**

Write each detail alongside its expected data type.

For example:

- title — String
- price — Number
- isAvailable — Boolean

Your fields:

- make — String
- model — String
- year — Number
- licensePlate — String
- mileage — Number
- image — String
- owner — ObjectId (reference to `User`)
- serviceLogs — Array of embedded `ServiceLog` documents

### Your Second Additional Schema

**What details do you need to store?**

- title — String
- category — String (enum: `Oil Change`, `Tires`, `Brakes`, `Battery`, `Inspection`, `Repair`, `Other`)
- date — Date
- mileageAtService — Number
- cost — Number
- notes — String
- isCompleted — Boolean

## 4. Think About Your User Schema 

Our MEN Auth Template already provides a User schema that allows users to create accounts and sign in.

However, you are allowed to add additional fields to this schema to meet the needs of your application!

For example:

- A profile picture
- A display name
- A short biography
- A city
- A favorite category
- A list of saved items
- A company name

Keep the existing username and password fields, but feel free to add more!

**What additional information, if any, would you like to store about your users? (Put NONE if you don't want to change the User schema at all)**

- NONE

### User Roles (Optional)

Not every user necessarily needs to have the same permissions.

For example:

- **Customer:** Can browse products and submit orders.
- **Employee:** Can update the status of orders.
- **Admin:** Can manage products and users.

Other applications might have roles such as:

- Student and instructor
- Organizer and attendee
- Client and freelancer
- Resident and maintenance staff

You are not required to implement multiple roles. Many applications work perfectly well with just one type of user.

**Would your application benefit from different user roles?**

Not necessarily. Every user manages their own private garage of cars and service logs using ownership checks (`owner`).

**If yes, what would those roles be, and what could each role do?**

In the future, a `mechanic` role could let workshops add verified service records to a customer's vehicle.

## 5. Think About Relationships

Think back to our Open House application.

Each listing had an `owner`, and each question had an `author`.

These relationships allowed us to identify which user a particular piece of data belonged to.

Your application must also have at least one relationship between an additional schema and the User schema.

**Which of your schemas will be related to the User schema?**

`Car` (and `ServiceLog` is embedded inside `Car`).

**Describe the relationship in a sentence.**

For example: Each maintenance request belongs to the user who submitted it.

A user can own zero or many cars, and each car belongs to one user (`owner`); a car can also contain zero or many embedded service logs.

## 6. Think About Functionality and Permissions

Your application must have full CRUD functionality for at least one of your additional models:

- **Create:** Add new data.
- **Read:** View existing data.
- **Update:** Change existing data.
- **Delete:** Remove existing data.

**Which model will have full CRUD functionality?**

`Car`

**What actions should require a user to be signed in?**

Protected with `isSignedIn`: viewing the garage, opening a car's details and service history, creating/editing/deleting a car, and adding/reading service logs. Visitors who aren't signed in can only view the landing page with Sign In / Sign Up links.

## 7. Choose a Visual Theme

Your application should have a consistent appearance.

Start thinking about how you would like your application to look and feel.

For example:

- Minimal and modern
- Elegant and sophisticated
- Bright and playful
- Warm and welcoming
- Professional and corporate
- Dark and futuristic

**Which style would suit your application?**

Clean, modern, and dashboard-like so mileage, dates, and costs are easy to scan.

**What colors would you like to use?**

Slate gray/charcoal for navigation and text, crisp white/light gray for cards and backgrounds, and electric blue or racing red for primary buttons and badges.

**Are there any websites or applications that inspire you?**

CARFAX Car Care, Drivvo, and modern automotive dashboards.

You do not need to create a wireframe or choose exact colors yet.

## 8. Explore Stretch Goals

A stretch goal is an optional feature that you can work on after your application's essential features are complete.

One way to add interesting functionality to your application is by using an external API.

An external API allows your application to request information or functionality from another service.

For example, instead of building your own mapping software, your application could use a maps API to display locations.

Some ideas include:

- **Maps:** Display locations or nearby places.
- **Artificial Intelligence:** Add an AI assistant or recommendation feature.
- **Recipes and Nutrition:** Search recipes or retrieve food information.
- **Weather:** Display weather forecasts.
- **Books:** Retrieve book information and covers.
- **Currency Conversion:** Convert prices between currencies.
- **Image Upload:** Use a file upload or image hosting service to allow users to upload their own images.

You don't need to know how these services work yet. Keep in mind that some public APIs require an account, an API key or payment.

**Are there any additional features or APIs you would be interested in exploring?**

- Filtering service logs by category
- Image upload for cars and receipts, or a VIN decoder API (like NHTSA)

**How would these features benefit your application's users?**

They speed up adding vehicles, make finding past repairs easier, and simplify tracking total maintenance spending.

## 9. Start Thinking About User Stories

A user story describes something a user wants to accomplish.

We normally write user stories using this format:

As a [type of user], I want to [perform an action], so that [reason].

For example:

- As a resident, I want to submit a maintenance request so that I can report a problem in my apartment.
- As a resident, I want to view my previous requests so that I can check their status.
- As a maintenance employee, I want to update the status of a request so that the resident knows when the problem has been resolved.

Write three possible user stories for your application.

If you are considering multiple user roles, remember to think about each type of user.

1. As a user, I want to add a new car to my garage so that I can track its details and mileage.
2. As a user, I want to view all my saved cars and their details so that I can easily check on my vehicles.
3. As a user, I want to open one car so that I can see its full details and service history.
