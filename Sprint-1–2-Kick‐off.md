# Sprint 1 Kick-off (Weeks 1–2)

## Objectives

* Set up environment (RVM/ASDF, Rubocop).
* Initialize Rails app with MVC skeleton.
* Implement **JWT user registration & login**.
* Build `User` and `Event` models.
* Run migrations for users and events.
* JSON API endpoints for creating & viewing events.

## Deliverables

* Rails project pushed to GitHub.
* JWT auth working.
* Events can be created and listed via API.
* CI pipeline with Rubocop.

## Demo (end of Sprint 1)

* User registers and creates an event via API.

---

# Sprint 2 Kick-off (Weeks 3–4)

## Objectives

* Add roles: **Admin, Organizer, Participant**.
* Implement access control (Pundit/CanCanCan or custom filters).
* Add event validations (future date, unique title).
* Add Rails Views for listing events.
* Integrate ruby-lint into CI.
* Write first unit tests with RSpec.

## Deliverables

* Roles & access restrictions in place.
* Validations prevent incorrect data.
* Event list visible via View.
* Linting + CI integration updated.
* RSpec unit tests run successfully.

## **Demo 1** (end of Sprint 2)

* Full MVP: platform with users, roles, and basic CRUD for events.
