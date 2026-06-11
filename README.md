GROUP MANAGEMENT SYSTEM

A simple web-based CRUD application for managing customer groups. Built for internship demonstration.

FEATURES
- Add new groups with unique name validation
- View all groups with active/inactive status
- Update existing group names
- Soft delete (activate/deactivate groups)
- Hard delete for inactive groups only
- Form validation with error messages

DATABASE SCHEMA
- group_id    | INT (PK)      | Unique identifier
- group_name  | VARCHAR(255)  | Unique group name
- is_active   | BOOLEAN       | Soft delete flag
- created_at  | DATETIME      | Creation timestamp
- updated_at  | DATETIME      | Last update timestamp

HOW TO USE
1. Open group-management.html in any browser
2. No server or database setup needed
3. Data saves automatically in browser

ADD GROUP
1. Click "+ Add Group"
2. Enter unique group name
3. Click "Add Group"
4. Returns to dashboard automatically

EDIT GROUP
1. Click "Edit" on any row
2. Change the name
3. Click "Update Group"

SOFT DELETE
1. Click "Deactivate" to hide a group
2. Click "Activate" to restore it
3. Inactive groups show grayed out

DELETE GROUP
1. Only inactive groups can be deleted
2. Click "Delete" on an inactive group
3. Confirm in the popup

VALIDATION RULES
- Empty name → "Group name is required"
- Duplicate name → "Group Already Exists!!!"
- Delete active → "Only inactive groups can be deleted!"

TECH STACK
- HTML5 + CSS3 + Vanilla JavaScript
- localStorage for data persistence
- No dependencies required

For internship demonstration purposes