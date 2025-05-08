
### 📦 `Database` Overview

Welcome to the **StateForce** database wiki page. This section serves as the central place to understand how our database is structured, how to run it locally, and how to contribute to its data model and structure.

---

### 🛠️ Database Engine

We use **PostgreSQL** as our relational database engine.

* **Version**: `>= 17.4`
* Chosen for: stability, strong data integrity, and support for geospatial data (via PostGIS, future-proofing our needs).

---

### 📁 DB Schema & Documentation

The full ERD and schema documentation are hosted on **dbdocs.io**:

👉 [View the full schema on dbdocs.io](https://dbdocs.io/embed/aa754b4ad5df220f9fd90953db9a33d2/618ef85015ea4f03a8db7aace278d93d)

This includes:

* Tables and attributes
* Relationships (FKs, associations)
* Descriptions for each model

---

### 🚀 Getting Started Locally

To spin up the database in your local environment:

#### 1. **Install PostgreSQL**

Make sure PostgreSQL is installed on your system (via Homebrew or another method):

```bash
psql --version
brew install postgresql
brew services start postgresql
```

#### 3. **Database Configuration**

Check `config/database.yml` for credentials and connection settings and set the environment variables at .env file

#### 2. **Setup the Database**

In your Rails project, run:

```bash
rails db:create db:migrate db:seed
```


---

### 🌱 Seed Data

We use a `db/seeds.rb` file to prepopulate the database to development:
To seed the database:

```bash
rails db:seed
```

---

### 🧪 Resetting the DB

To reset your local database:

```bash
rails db:reset
```

This will drop, recreate, migrate, and seed the database from scratch.

---

### 📌 Notes

* If you add or change models, always run `rails db:migrate` and ensure `schema.rb` is updated.
* Migrations should be atomic and reversible.
* Keep seed data minimal, clean, and realistic.