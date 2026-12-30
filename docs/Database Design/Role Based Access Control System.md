```mermaid
---
title: Role-Based Access-Control System
config:
  theme: neo-dark
---
erDiagram
APP_USERS ||--|{ USER_ROLES : has
APP_USERS {
    uuid id "Surrogate Key"
    varchar hashed_password "Encrypted user password"
    varchar email "User's unique login email"
    timestamp created_at "When the user was added"
    timestamp updated_at "When the user's information was updated"
    bool is_active "Account status. [active, inactive]"
}

USER_ROLES }|--|| ROLES : has
USER_ROLES {
    int id "Surrogate Key"
    uuid user_id "References id in APP_USERS"
    int role_id "References id in ROLES"
}

ROLES ||--|{ ROLE_PERMISSIONS: has
ROLES {
    int id "Surrogate Key"
    varchar name "Name of the Role"
    timestamp created_at "When the role was created"
    timestamp updated_at "When the role was updated"
}

ROLE_PERMISSIONS ||--|{ PERMISSIONS : has
ROLE_PERMISSIONS {
    int role_id "References id in Roles"
    int permission_id "References id in Permissions"
}

PERMISSIONS {
    int id "Surrogate Key"
    varchar name "Name of the permission"
    timestamp created_at "When the permission was created"
    timestamp updated_at "When the permission was updated"
}
```
