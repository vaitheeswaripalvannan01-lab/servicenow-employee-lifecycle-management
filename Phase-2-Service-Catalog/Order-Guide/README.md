## 3. Order Guide Implementation

### Order Guide – New Hire Package

**Description:**

The New Hire Package Order Guide is designed to simplify the onboarding process by allowing HR or administrators to request multiple services and resources for a new employee through a single request.

Based on the selected options, the Order Guide helps coordinate the required services, including employee details, department information, laptop requirements, access cards, and other IT resources.

**Order Guide Name:** New Hire Package

**Implementation Details:**

- Created an Order Guide named **New Hire Package**.
- Configured variables to collect new employee information.
- Added reference fields for Department, Manager, and Location.
- Configured conditional questions based on employee selections.
- Included laptop and other IT equipment requirements.
- Configured Catalog UI Policies to control variable visibility and mandatory requirements.
- Configured Rule Base conditions to determine which catalog items should be included in the Order Guide.

### Variables Configuration

The following variables have been configured for the New Hire Package Order Guide:

| Variable Name | Variable Type | Purpose |
|---|---|---|
| Full Name | Single Line Text | Enter the new employee's full name |
| Job Title | Lookup Select Box | Select the employee's job title |
| Department | Reference | Select the employee's department |
| Manager | List Collector | Select the reporting manager |
| Start Date | Date | Specify the employee's joining date |
| Location | Reference | Select the employee's work location |
| Employment Type | Multiple Choice | Select the employment type |
| Laptop Needed | Yes / No | Identify whether a laptop is required |
| Laptop Type | Label | Display the laptop selection section |
| Windows | Checkbox | Select a Windows laptop |
| Mac | Checkbox | Select a Mac laptop |
| Additional Monitor | Yes / No | Identify whether an additional monitor is required |
| Access Card | Yes / No | Identify whether an access card is required |
| Email and VPN | Yes / No | Identify whether email and VPN access are required |

### Variable Sets

Variable Sets are used to group reusable variables and maintain consistency across catalog items.

- Configured the required Variable Sets for the Order Guide.
- Reusable variables can be maintained centrally and added to multiple catalog items where applicable.

### Catalog UI Policies

Catalog UI Policies are configured to dynamically control the visibility and mandatory status of variables based on user selections.

**Purpose:**

- Display or hide relevant variables based on selections.
- Make required fields mandatory when applicable.
- Improve the user experience by showing only relevant questions.
- Control the laptop selection fields based on the Laptop Needed response.

### Rule Base Configuration

Rule Base conditions are configured to determine which catalog items should be included in the Order Guide.

**Purpose:**

- Evaluate the user's selections.
- Automatically include relevant catalog items.
- Ensure that the required services and resources are requested together.
- Avoid including unnecessary catalog items.

---

### Implementation Screenshots

**Order Guide – New Hire Package**

<img width="1512" height="671" alt="image" src="https://github.com/user-attachments/assets/57c59511-d957-46c7-994a-41d7db72b2d4" />

**Variables Configuration**

<img width="1510" height="801" alt="image" src="https://github.com/user-attachments/assets/083ef82c-5ed5-4491-bd4d-760be8dd1295" />

**Catalog UI Policies**

<img width="1191" height="639" alt="image" src="https://github.com/user-attachments/assets/366fd21e-691d-4d8a-a15e-ee2b17793b15" />

**Rule Base Configuration**

<img width="1194" height="691" alt="image" src="https://github.com/user-attachments/assets/ab412374-6d8e-410b-8696-e519893d5554" />

**Order Guide – Employee Portal**

<img width="1506" height="782" alt="image" src="https://github.com/user-attachments/assets/c51c2e1e-84a4-476d-9eac-e6795813227a" />
