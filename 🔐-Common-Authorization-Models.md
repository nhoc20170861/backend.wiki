## 1. Discretionary Access Control (DAC)
- **Definition**: Resource owner decides who can access their resources.  
- **Example**:  
  - Alice owns `report.docx` and explicitly grants Bob **read access**.  
  - Windows file sharing: right-click → *Properties → Security → Add user → Grant read/write*.  

---

## 2. Mandatory Access Control (MAC)
- **Definition**: Access is enforced by a central authority, based on labels/classifications. Users cannot change permissions.  
- **Example**:  
  - Military systems:  
    - Document classified as **Top Secret**.  
    - Only users with **Top Secret clearance** can access it.  
  - Linux SELinux policies force which processes can read/write certain files.  

---

## 3. Role-Based Access Control (RBAC)
- **Definition**: Access is assigned to roles, and users inherit permissions from their roles.  
- **Example**:  
  - In a hospital system:  
    - Role **Doctor** → Can read/write patient records.  
    - Role **Nurse** → Can read patient records only.  
    - Assigning Alice the **Doctor** role automatically grants her doctor permissions.  

---

## 4. Attribute-Based Access Control (ABAC)
- **Definition**: Access is based on attributes of user, resource, and environment. Policies are expressed as logical rules.  
- **Example**:  
  - Policy: *"A manager can approve expense reports if the report amount < $5000 and requestor is in their department."*  
  - Attributes:  
    - User: role = "Manager", department = "Finance"  
    - Resource: type = "ExpenseReport", department = "Finance"  
    - Environment: request_time = "09:00–17:00"  

---

## 5. Access Control Lists (ACLs)
- **Definition**: Each resource maintains a list of subjects and their allowed actions.  
- **Example**:  
  - `bucket1` in AWS S3 ACL:  
    - Alice → `READ`, `WRITE`  
    - Bob → `READ` only  
  - Network router ACL: allow traffic from `192.168.1.0/24`, deny from others.  
