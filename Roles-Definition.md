# Roles Definition

This page describes the user roles available in StateForce and their responsibilities.

## Available Roles

### 1. **Administrator**
- Full access to all system features and settings.
- Can create, update, and delete users and roles.
- Manages system configuration and sensitive data.

### 2. **Operator**
- Manages emergency resources in real time.
- Can assign tasks, update incident statuses, and view all operational data.
- Limited access to configuration and user management.

### 3. **Supervisor**
- Oversees operator activity and resource allocation.
- Can generate reports and monitor system usage.
- Cannot modify system configuration or users.

### 4. **Guest**
- Read-only access to certain dashboards or public data.
- Cannot perform any data modifications or resource assignments.

## Role Matrix Overview

| Action/Permission        | Administrator | Operator | Supervisor | Guest |
|------------------------- |:------------:|:--------:|:----------:|:-----:|
| Manage users             |      ✓       |          |            |       |
| Update system settings   |      ✓       |          |            |       |
| Assign resources         |      ✓       |    ✓     |            |       |
| View all data            |      ✓       |    ✓     |     ✓      |   ✓   |
| Generate reports         |      ✓       |          |     ✓      |       |
| Read-only dashboard      |      ✓       |    ✓     |     ✓      |   ✓   |

## Notes

- Roles and permissions can be extended as the system evolves.
- Detailed access policies are described in the [Role Access Policy](Role-Access-Policy) page.

---

For suggestions or changes to roles, please contact the project administrator.