<details>
  <summary><strong>Deliverable 1: Project definition and Software Requirements Specification</strong></summary>

# Deliverable 1: Project definition and Software Requirements Specification

## 1. Introduction

### 1.1. Product perspective

**CarVruum** is a lightweight web application where users can **publish used-car listings**, **discover and filter vehicles**, **save favorites**, **compare listings**, and **contact sellers**. CarVruum is implemented with **Django** and targets the used-vehicle marketplace domain.

**Codebase**  
The system is built around a Django backend with first-class support for listing media, enforcing **a minimum of 1 and a maximum of 10 photos per vehicle**. The codebase is designed to remain **modular and extensible**, enabling future capabilities (e.g., notifications, identity verification, reporting/analytics, and payments) without requiring core architectural rework.

**Deployment context (future)**  
CarVruum will run on the **latest stable release of Python** and will be packaged and deployed using **Docker containers**. Hosting strategy (provider and operating model) will be **evaluated and selected later**.

**Interfaces**  
- A **responsive web user interface** supporting buyer, seller, and administrative workflows.  
- **HTTP/HTTPS** as the primary transport for user interactions and system operations.  
- A **REST API ** to decouple business logic from presentation, thereby improving testability, enabling future clients (e.g., mobile applications), and facilitating integrations with external services when required.

**External services (future)**  
Depending on the final scope, CarVruum may integrate with optional third-party services such as a **payment gateway**, **geolocation/maps**, **notification delivery** (email/SMS/push), **analytics**, and/or **WhatsApp** (via direct linking or formal API integration) to support buyer–seller communication.

**Resource footprint**  
The runtime footprint is expected to vary based on deployment topology and workload characteristics (e.g., concurrent users, search/filter complexity, and image volume). In practice, the dominant storage driver will be listing media, given the allowance of up to **10 images per listing**.

**Data scope**  
CarVruum stores vehicle listing data (attributes, pricing, photos, and location) and a constrained user profile consisting of:  
- **username**  
- **phone number**  
- **email address**  
- **city**  
- **published vehicles**  
- **favorites**


### 1.2. Product functions

* User registration, login, and logout.
* Display vehicle listings (new and used).
* Upload vehicle details (including images and specifications).
* Search vehicles by filters (price, brand, year, mileage).
* Save favorite vehicles.
* Real-time messaging between buyers and sellers.


### 1.3. User characteristics

The main audience of the web application will consist of individual users interested in buying or selling vehicles, as well as dealerships that wish to display and commercialize their automobiles through the platform. The target audience is people aged 18 and over, including the general public interested in the vehicle buying and selling market.

### 1.4. Limitations

* **Security** The web application will manage basic personal user information, including contact details and login credentials. Authentication and access control mechanisms will be implemented to protect user data. Verification between buyer and seller will be carried out through the chat feature, which allows the exchange of messages and images; however, the platform is not responsible for the accuracy or authenticity of the information shared between users.

* **Connectivity** An internet connection is required for the proper operation of the application, including registration, login, vehicle listing, search functionality, and the use of the chat feature with image sharing.

* **Scope** The platform is limited to facilitating contact between vehicle buyers and sellers through vehicle listings and direct communication. Online payments, financing services, and legal purchase–sale procedures are not included in this version of the system.

* **Performance** The system is designed to support a moderate number of concurrent users, ensuring acceptable response times under normal usage conditions.

* **Communication** The chat feature supports text messages and image sharing between buyers and sellers. Advanced communication features such as voice calls, video calls, or file sharing other than images are not supported.

* **Compatibility** The web application is optimized for modern web browsers, and proper operation is not guaranteed on outdated browsers or devices with limited technical capabilities.

---

## 2. Specific requirements

### 2.1. Functional Requirements (FR)

| ID | Requirement (exact wording) | Priority | Sprint |
| :-- | :-- | :-- | :-- | 
|FR1 | IF the user clicks login THEN THE system SHALL display a window where he can enter his username and password | Must | S1 |
|FR2 | IF the user enters incorrect credentials during login THEN THE system SHALL display an authentication error message | Must | S1 |
|FR3 | IF the user clicks sign in THEN THE system SHALL display a window where he can fill up the details of the new account | Must | S1 |
|FR4 | THE SYSTEM SHALL PROVIDE the users WITH THE ABILITY TO upload vehicle listings including images and specifications | Must | UNDEFINED |
|FR5 | THE system SHALL ALLOW users to list vehicles for sale (new and used) through a standardized form | Must | UNDEFINED |
|FR6 | WHILE a user is browsing, THE system SHOULD PROVIDE advanced filters (price, brand, year, mileage) to narrow search results | Should | UNDEFINED |
|FR7 | IF a user finds a vehicle of interest, THEN THE application SHALL ALLOW the user to add the vehicle to a favorites list | Must | UNDEFINED |
|FR8 | THE application SHOULD ALLOW users to select multiple vehicles to compare their specifications side-by-side | Should | UNDEFINED |
|FR9 | AFTER a buyer initiates contact, THE system SHALL PROVIDE a real-time buyer-seller chat interface | Must | UNDEFINED |
|FR11 | THE web application COULD PROVIDE THE users WITH THE ABILITY TO customize their profile (avatar, bio, contact preferences) | Could | UNDEFINED |
|FR12 | IF a user is logged in, THEN THE system SHALL PROVIDE a dashboard to manage their active vehicle sales | Must | UNDEFINED |
|FR13 | THE system SHALD PROVIDE real-time notifications to users regarding chat messages or status updates on their listings | Should | UNDEFINED |
|FR14 | THE application SHALL PROVIDE sellers WITH THE ABILITY TO view reports and statistics on their active vehicle listings | Should | UNDEFINED |
|FR15 | THE system SHALL MAINTAIN a history of all transactions and past interactions for both buyers and sellers | Must | UNDEFINED |
|FR16 | THE application SHALL display all active listings in a grid or list view for public browsing | Must | UNDEFINED |
|FR17 | WHILE a user is searching, THE system SHOULD PROVIDE location of the vehicles to find vehicles within a specific area | Should | UNDEFINED |
|FR18 | THE system SHALL PROVIDE a profile visualization page for users to view seller ratings and public information | Must | UNDEFINED |
|FR19 | THE system SHALL PROVIDE sellers WITH THE ABILITY TO edit vehicle information for their existing listings | Must | UNDEFINED |
|FR20 | IF a seller decides to remove a vehicle, THEN THE application SHALL ALLOW them to delete the publication permanently | Must | UNDEFINED |
|FR21 | THE application SHOULD ALLOW users to report a publication IF it contains inappropriate content or fraudulent information permanently | Should | UNDEFINED |

### 2.2. Usability requirements

| ID | Usability Requirement (exact wording) | 
| :--- | :--- |
| UR1 | THE application SHALL be responsive, allowing users to browse and manage listings seamlessly on both desktop and mobile devices 
| UR2 | THE vehicle upload form SHALL be intuitive, allowing a user to complete a listing in fewer than 5 minutes | 
| UR3 | THE system SHALL PROVIDE clear visual feedback within 2 seconds AFTER a user performs a search or applies filters | 
| UR4 | THE chat interface SHALL be designed to mimic familiar messaging apps to minimize the learning curve for buyers and sellers | 
| UR5 | IF a user encounters an error during payment or registration, THEN THE system SHALL display a human-readable message explaining how to fix it | 
| UR6 | THE application SHOULD PROVIDE a "Dark Mode" option to improve readability in low-light environments | 
| UR7 | ALL critical actions, such as "Delete Publication", SHALL REQUIRE a secondary confirmation to prevent accidental data loss 

### 2.3. Logical database requirements

| ID | Requirement |
| :--- | :--- |
| **LDR-01** | **Vehicle Entity:** Stores `marca`, `modelo`, `anio` (max_length=100/10), `precio` (max_digits=12), `kilometraje` (int), and `imagen` (ImageField). |
| **LDR-02** | **Venta (Sales) Entity:** Stores financial snapshots including `precio_unitario`, `impuesto`, and `total` (decimal_places=0) to ensure historical price integrity. |
| **LDR-03** | **Relationships:** A `Vehicle` belongs to one `User` (FK) and can be marked as favorite by multiple `Users` (M2M). One `Vehicle` can have multiple `VehicleImage` (FK). |
| **LDR-04** | **Accessing Capabilities:** The system SHALL provide indexing and ordering by `creado_en` (descending) for the sales history to optimize dashboard performance. |
| **LDR-05** | **Data Retention:** Transactional data in the `Venta` table SHALL be retained permanently for legal and accounting purposes, even if the original `Vehicle` listing is deleted. |
| **LDR-06** | **Frequency of Use:** `Vehicle` and `VehicleImage` tables are high-frequency read/write entities, whereas `Venta` is high-frequency write but low-frequency read (archival style). |
| **LDR-07** | **Conversation Entity:** Stores a unique link between a `vehicle`, a `buyer`, and a `seller` to prevent duplicate chat threads for the same listing. |
| **LDR-08** | **Message Entity:** Stores `text` (TextField), `image` (upload_to="chat_images/"), and tracking timestamps (`created_at`, `read_at`). |
| **LDR-09** | **Relationships:** A `Message` is linked to one `Conversation` (FK) and one `User` as the sender (FK). |
| **LDR-10** | **Accessing Capabilities:** The system SHALL provide message ordering by `created_at` (ascending) to maintain chronological consistency in chat views. |
| **LDR-11** | **Frequency of Use:** The `Message` table is a very high-frequency read/write entity, requiring optimized querying for real-time interaction. |
| **LDR-12** | **Data Retention:** `read_at` status is updated only once per message to track interaction, and images are stored in a specific `chat_images/` directory. |

### 2.4. Constraints

| ID | Constraint |
| :--- | :--- |
| **DC-01** | **Database Integrity:** Sales records SHALL use `models.PROTECT` on `vehicle`, `comprador`, and `vendedor` relations to prevent deletion of historical transaction data. |
| **DC-02** | **Data Consistency:** The `Conversation` model MUST enforce a `unique_together` constraint on (`vehicle`, `buyer`, `seller`) to prevent redundant chat threads. |
| **DC-03** | **Financial Precision:** All monetary fields (`precio`, `total`, `impuesto`) SHALL use `DecimalField` with 0 decimal places to maintain integer consistency. |
| **DC-04** | **Snapshot Integrity:** The `Venta` model SHALL store a static snapshot of vehicle data (`marca`, `modelo`, `ano`) to ensure receipts remain unchanged if the original listing is edited. |
| **DC-05** | **Calculated Fields:** The `total` and `impuesto` fields MUST be automatically calculated and quantized to integers before saving to ensure financial accuracy. |

---

## 3. Video

[Link al video](https://youtu.be/Fzt7gXT9xsg)

---

</details>



<details>
  <summary><strong>Deliverable 2: Solution design and Functionality preview</strong></summary>

# Deliverable 2: Solution design and Functionality preview

## 1. Architecture & Data 

### 1.1. Deployment Diagram

<img width="900" height="740" alt="Deployment_diagram" src="https://github.com/user-attachments/assets/39114ffa-759c-40f1-9b60-f4fb5fe7d121" />

### 1.2. Component Diagram 

<img width="900" height="455" alt="Diagrama de componentes" src="https://github.com/user-attachments/assets/c839024e-ec9e-4fc1-8c9d-a84b6b6eba7f" />

### 1.3. Data Model

<img width="900" height="350" alt="Modelo de Datos drawio" src="https://github.com/user-attachments/assets/30bd0a55-70d2-4b36-968b-4dac3996330f" />

## 2. Mockups

[MockUp Carvruum](https://clean-photo-99314488.figma.site/)

## 3. Video

[Link al video](https://youtu.be/uvL6JVgX4KE)

</details>

<details>
  <summary><strong>Deliverable 3: MVP</strong></summary>

# Deliverable 3: MVP

## 1. Architecture and Data

### 1.1. Deployment Diagram

<img width="900" height="740" alt="WhatsApp Image 2026-04-14 at 20 06 22" src="https://github.com/user-attachments/assets/154171fc-8d83-4e7d-9ebb-ce1809b39354" />

For this submission I improved the deployment diagram taking into account the professor's feedback, who pointed out that the previous diagram mixed deployment elements with internal code details such as the .py files, which does not correspond to the correct notation for this type of diagram. For that reason I removed all those files and instead represented the account and car applications as components with their described responsibility, which is the appropriate level of abstraction. I also added the specific versions of each technology used such as Django 5.1, Python 3.13, SQLite 3 and Windows 10/11, since the sprint explicitly required it. I also included the Operating System as an execution environment, which was a real node missing from the previous diagram, and added the WSGI Server as an artifact to represent how Django runs the server. Finally, I specified in the arrow pointing to the database that the communication is handled through the Django ORM, so that the interactions between nodes are clearer and more complete.

### 1.2. Component Diagram
<img width="656" height="498" alt="component_diagram drawio" src="https://github.com/user-attachments/assets/8e9f5689-2d46-4436-b2e1-7efe5762c5fc" />


### 1.3. Data Model

<img width="900" height="350" alt="Modelo de Datos drawio" src="https://github.com/user-attachments/assets/30bd0a55-70d2-4b36-968b-4dac3996330f" />

## 2. Corporate Image

### Logo

<img width="500" height="165" alt="logo" src="https://github.com/user-attachments/assets/5f996c62-40e6-4d2c-8dba-4ec3c5e18e1e" />

### Slogan

UI/web → Buy and sell cars without friction.

### Color palette

Base →
Deep Black `#0B0B0D`

Secondary →
Medium Gray `#3A3A40`
Light Gray `#D1D1D6`

Accent Color →
Elegant Electric Blue `#2563EB`

## 3. Repository

[requirements.txt al dia](https://github.com/SimonCastroV/CARVRUUM/blob/main/requirements.txt)

[README al dia](https://github.com/SimonCastroV/CARVRUUM/blob/main/README.md)

## 4. Video

[Video](https://youtu.be/Nf06nc_y36U)

Evidencia de la percepción de los usuarios potenciales:

Se ve bonita, limpia y organizada. Me gustan los colores azules porque hacen que la página se vea seria y agradable. También me gusta que desde el principio se entiende que es una página para comprar y vender carros.

“Se ve moderna.”
“Me gustan los colores.”
“Se entiende rápido para qué sirve.”
“Me gusta que tenga botón para publicar y para buscar.”
“Está chévere que tenga el chat incluido porque eso facilita hablar con el vendedor.”

## 5. Project Management

### 5.1. Backlog

[Backlog](https://github.com/users/SimonCastroV/projects/8)

### 5.2. Weekly Meetings

[Weekly Meetings](https://github.com/SimonCastroV/CARVRUUM/wiki/%F0%9F%93%9D-Reports#weekly-7-2026-03-16)

### 5.3. Retrospective

[Retrospective](https://github.com/SimonCastroV/CARVRUUM/wiki/%F0%9F%92%A1-Retrospectiva)

</details>

<details>
  <summary><strong>Deliverable 4: MVP + Documentation</strong></summary>

# Deliverable 4: PMV + Documentation


# 1. Project requirements

| Requirement identifier | Requirement Description     | Developed (Yes / No) | Sprint |
|------------------------|-----------------------------|----------------------|---------|
| 1  | Login and register         | yes | 1 |
| 2  | Share vehicles             | yes | 2 |
| 3  | Add favorites              | Yes | 2 |
| 4  | Upload vehicles            | Yes | 2 |
| 5  | Edir vehicles information  | Yes | 2 |
| 6  | Filter vehicles            | Yes | 2 |
| 7  | Delete publication         | Yes | 2 |
| 8  | Landing page               | Yes | 2 |
| 9  | Vehicle status             | Yes | 3 |
| 10 | Profile visualization      | Yes | 3 |
| 11 | History                    | Yes | 3 |
| 12 | Chat                       | Yes | 3 |
| 13 | Customize profile          | Yes | 3 |
| 14 | Email verification         | Yes | 3 |
| 15 | Compare vehicles           | Yes | 3 |
| 16 | Report and statistics      | Yes | 4 |
| 17 | Report a publication       | Yes | 4 |
| 18 | Geolocalitation            | Yes | 4 |
| 19 | 2A Login security          | Yes | 4 |
| 20 | Listings                   | yes | 4 |
| 21 | Notifications              | Yes | 4 |

# 2. System design

## 2.1. Deployment View
<img width="895" height="720" alt="WhatsApp Image 2026-05-13 at 12 36 08" src="https://github.com/user-attachments/assets/2defd334-c4f4-482a-8e16-9ba534131ba6" />

## 2.2. Implementation View
<img width="895" height="480" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/d322b4a6-0e00-4eed-9078-e653675280be" />

## 2.3. Data Model
<img width="895" height="460" alt="Modelo de Datos drawio" src="https://github.com/user-attachments/assets/c8f0da2d-3a63-4425-badb-521bc33aa1e6" />

# 3. Usability analysis

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|------------------------|-----------------------------|---------------------------------------|
| In the map section, when it moves, the cars stop appearing | It could be possible to implement an algorithm that crops the map from the JavaScript library | No |
| The login should have two-step verification like in the registration | Using the same Django SMTP library it can be done | yes |
| The photos should appear on the cars | Although we know it is the right thing to do, uploading the media folder would be tedious to clone or pull from the repository, and as a matter of good practices, we assume it is not the right thing to do. | no |

# 4. Repository
[README](https://github.com/SimonCastroV/CARVRUUM/blob/main/README.md) updated.

# 5. Video
[Link to video](https://youtu.be/kZFJBfttUBU)

# 6. Project Management

## 6.1. Backlog
[Link to Backlog](https://github.com/users/SimonCastroV/projects/8)

## 6.2. Weekly Meetings
[Link to weeklies](https://github.com/SimonCastroV/CARVRUUM/wiki/%F0%9F%93%9D-Reports#weekly-12-2026-04-20)

## 6.3. Retrospective
[Link to retrospectives](https://github.com/SimonCastroV/CARVRUUM/wiki/%F0%9F%92%A1-Retrospectiva#retrospective-4)


</details>