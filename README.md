# Buddy System — Mentoring & Buddy Matching Platform (Ruby on Rails)

A Ruby on Rails web application for running **buddy / mentoring schemes** at universities, companies, or communities.  
It supports **program (scheme) management, enrollments, questionnaires, automated matching, messaging/email workflows, reporting, and admin dashboards**.

> Educational project (KCL group project). Public portfolio repo.

---

## Project Overview

My contributions: auth/session guardrails, matching automation, and admin tooling.

**Buddy System** helps organizers run structured buddy/mentoring programs end-to-end:

- Create and manage **Schemes** (programs) under **Departments**
- Collect participant data via **Questionnaires / Questions / Answers**
- Manage **Enrollments** (mentor/mentee participation) and invite links
- Perform **manual or automatic matching** and record results
- Send operational emails (invites, match notifications, admin alerts)
- Provide admin tooling for moderation and **reports**

Typical use cases:
- Buddy programs for onboarding and networking
- Mentor–mentee matching events at scale
- Community pairing and support programs

---

## Key Modules (High-level)

### Domain Models
- **Admin**: admin accounts with authentication and scoped access (e.g., by scheme/department)
- **User**: participant accounts (mentor/mentee role determined by enrollment)
- **Scheme**: program container (dates, rules, description, department)
- **Department**: organizational grouping for schemes/admin access
- **EnrollIn / EnrollLink / EnrollInMailing**: enrollment workflow + invite links + bulk mailings
- **Questionnaire / Question / Answer**: survey structure and responses used for matching
- **Match**: stores final pairings (mentor_id, mentee_id, scheme_id)
- **MailingList**: email list management
- **Report**: reporting/moderation workflow

### Controllers & Workflows
- Session controllers for **User/Admin login**
- RESTful CRUD flows across schemes/departments/users/enrollments
- Matching flow:
  - manual matching (UI)
  - automatic matching using **survey answers** + constraints
  - saving matches and triggering email notifications

### Mailers
- Match notifications, admin alerts, enrollment/invite emails, etc.

---

## Matching (How it Works)

The platform supports **manual and automatic matching**.
A common workflow:

1) Users enroll into a scheme (mentor/mentee)  
2) Users complete questionnaires (answers stored per scheme)  
3) Admin runs **auto-matching** (or manually pairs)  
4) Pairings are stored in `Match` and notifications can be sent to both sides

---

## Local Installation

> You should have **PostgreSQL** and **Rails** installed.

1) Unzip the project  
2) `cd` into the directory  
3) Install dependencies:
- `bundle install`

4) Create and migrate DB:
- `rails db:create`
- `rails db:migrate`

5) (Optional) Seed test data:
- `rails db:seed`

---

## Mailing System Setup (Optional)

To enable outbound email:

1) Create `config/application.yml`  
2) Add the following keys:

- `email_username: "your email"`
- `email_password: "your password"`
- `admin_login_url: "url of admin login page"`
- `support_contact: "[any support contact]"`

3) Add `config/application.yml` to `.gitignore`

> Public repo note: **Do not commit real credentials or secrets.**

---

## Tech Stack

- Ruby 2.7.1p83  
- Rails 6.0.3.4  
- PostgreSQL

---

## Team (KCL Group Project)

- Zahra Sadat Ghorashi
- Jae Min An
- Kevin Quah
- Monjur Mohammed Mirza
- Justinas Kiskis
- Fatlir Topalli
- Rafat Yaghi

---

## Credits / References

### Declarations
A significant amount of code ideas have been borrowed from:
1. https://www.linkedin.com/learning/ruby-on-rails-6-essential-training/faster-better-less-painful-website-development?u=76208058  
2. https://hackernoon.com/building-a-simple-session-based-authentication-using-ruby-on-rails-9tah3y4j  
3. https://github.kcl.ac.uk/stvb2117/hello_rails_v3/

### Front-end
- https://getbootstrap.com/
- https://mdbootstrap.com/
- https://jquery.com/
- https://datatables.net/
- https://www.hiclipart.com/free-transparent-background-png-clipart-ztcdg
- https://unsplash.com
- https://fontawesome.com/
- https://images.freeimages.com
- https://stackoverflow.com/questions/41070556/how-can-i-prevent-duplicate-wrappers-on-a-jquery-datatable-when-navigating-back
- http://daneden.me/animate

### Backend (Ruby / Ruby on Rails)
- https://hackernoon.com/building-a-simple-session-based-authentication-using-ruby-on-rails-9tah3y4j
- http://www.refactoringrails.io/
- https://github.kcl.ac.uk/stvb2117/hello_rails_v3/
- https://www.rubyguides.com/2019/07/ruby-string-concatenation/
- https://stackoverflow.com/questions/16037597/ruby-array-checking-for-nil-array
- https://www.linkedin.com/learning/ruby-on-rails-6-essential-training/faster-better-less-painful-website-development?u=76208058
- https://www.rubydoc.info/github/codahale/bcrypt-ruby/BCrypt/Password#valid_hash%3F-class_method
- https://guides.rubyonrails.org/testing.html
- https://guides.rubyonrails.org/layouts_and_rendering.html
- https://www.xyzpub.com/en/ruby-on-rails/3.2/seed_rb.html
- https://guides.rubyonrails.org/active_record_validations.html
- https://rubygems.org/gems/activesupport/versions/5.2.4.4
- https://stackoverflow.com/questions/29101419/how-can-i-assert-two-different-values-for-two-different-objects-with-assert-dif
- https://justincypret.com/blog/activesupport-blank-vs-empty
- https://stackoverflow.com/questions/8258392/routes-in-rails-removing-actions-when-setting-up-a-resource

### Databases
- https://www.tutorialspoint.com/postgresql/postgresql_syntax.htm
- https://www.postgresqltutorial.com/psql-commands/
- https://stackoverflow.com/questions/769683/postgresql-show-tables-in-postgresql

### Git
- https://stackoverflow.com/questions/8965781/update-an-outdated-branch-against-master-in-a-git-repo
- https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet
- https://www.git-tower.com/blog/git-cheat-sheet/
