# 1. Introduction

This section describes the scope and context of the proposed system, providing key information on the product perspective, its main functions, intended users, and existing limitations.

---

## 1.1 Product Perspective

The proposed e-commerce platform is a **standalone web application** developed with **Django**, following a **Service-Oriented Architecture (SOA)**.  
It integrates **generative artificial intelligence** through APIs (e.g., Hugging Face, OpenAI) to process uploaded images and automatically generate product listing details such as title, description, tags, and category.

The system is **not a module of a larger application**, but it can integrate with external tools in the future (e.g., payment gateways, inventory management systems).

**a) System Interfaces:**  
- REST API endpoints for communication with AI services and internal components.

**b) User Interfaces:**  
- Responsive web-based interface for product creation, browsing, and AI-generated suggestions.

**c) Hardware Interfaces:**  
- Runs on standard web hosting infrastructure. No specialized hardware required for end-users.

**d) Software Interfaces:**  
- Connects to AI APIs, image processing libraries, and a relational database via Django ORM.

**e) Communications Interfaces:**  
- Uses HTTPS protocol for secure client-server communication.

**f) Memory:**  
- Optimized for image uploads up to **10 MB per file**. Server-side caching for AI responses.

**g) Operations:**  
- Users can register, log in, upload images, and publish listings.  
- Administrators can manage users and platform content.

**h) Site Adaptation Requirements:**  
- Requires configuration for deployment (database settings, API keys, hosting environment).

---

## 1.2 Product Functions

The system’s main functionalities include:

1. **User Account Management** – Registration, authentication, profile management.  
2. **Product Upload** – Upload product images through a guided form.  
3. **AI-Generated Listings** – Automatic creation of title, description, tags, and category from a single image.  
4. **Manual Editing** – Edit AI-generated content before publishing.  
5. **Public Storefront** – Product browsing, search, and filtering by category/keyword.  
6. **Preview Feature** – Review listings before publishing.  
7. **Admin Dashboard** – Manage users, listings, and platform settings.  
8. **Template Suggestions** – Provide optional text templates for manual entries.

---

## 1.3 User Characteristics

The platform is designed for two main user groups:

- **Non-technical users and first-time sellers**  
  - Little or no experience with online platforms or e-commerce.  
  - Minimal knowledge of SEO, pricing, or product description writing.  
  - Likely to use mobile devices for uploading and managing products.

- **High-volume sellers**  
  - Manage large inventories and require fast listing creation.  
  - May have e-commerce experience but seek time savings through automation.  
  - Comfortable with basic web tools, prefer minimal manual input.

The interface is designed to be **clear, intuitive, and accessible**, reducing cognitive load and supporting users with varying technical expertise.

---

## 1.4 Limitations

**a) Regulatory Policies:**  
- No compliance with specific e-commerce regulations beyond standard security and privacy measures in the MVP.

**b) Hardware Limitations:**  
- End-user devices must support modern web browsers; the server must handle concurrent image uploads efficiently.

**c) Interfaces to Other Applications:**  
- No integration with external marketplaces or payment gateways in the MVP.

**d) Parallel Operation:**  
- No multi-user simultaneous editing of the same listing.

**e) Audit Functions:**  
- No advanced transaction logging in MVP.

**f) Control Functions:**  
- Limited to administrative content moderation.

**g) Signal Handshake Protocols:**  
- Not applicable; uses standard HTTPS requests/responses.

**h) Quality Requirements:**  
- Target uptime ≥ 99%.  
- AI-generated content accuracy ≥ 80% relevance.

**i) Criticality:**  
- Non-critical system; downtime affects usability but not safety.

**j) Safety and Security Considerations:**  
- Secure login and encrypted communication.  
- No handling of PCI data in MVP.

**k) Physical/Mental Considerations:**  
- Designed for standard cognitive load.  
- Complies with standard HTML5 accessibility guidelines.

---

# 2. References

This section contains supporting information and relevant background that complements the Software Requirements Specification (SRS).

## a) Supporting Materials
- **Sample Input/Output Formats**:  
  Example image upload format (JPEG, PNG) and AI-generated output including title, description, tags, and category.
- **User Survey Results**:  
  Preliminary survey results indicate that 87% of sellers find manual listing creation time-consuming and repetitive.
- **Cost Analysis Study**:  
  Using AI to automate listings is projected to reduce creation time by 70%, leading to increased publishing capacity for sellers.

## b) Background Information
The platform uses a generative AI model fine-tuned for e-commerce to interpret product images and produce optimized listings.  
It supports multiple languages and is designed to integrate seamlessly with common online marketplaces.

## c) Problem Description
Manual creation of e-commerce listings is time-intensive and prone to inconsistencies.  
First-time sellers face technical barriers, while high-volume sellers struggle to scale.  
The software solves these issues by automating the listing creation process from a single image.

## d) Special Packaging Instructions
- **Code Packaging**: Delivered as a containerized web application for ease of deployment.
- **Security Requirements**: Follows OWASP security guidelines for web applications.
- **Export/Distribution**: Compliant with local and international export regulations.  
- **Initial Loading**: Includes a pre-configured AI model to minimize setup time.

**Note**: All the information in this section is provided for context and is **not** considered part of the formal requirements unless explicitly referenced in Section 3 of the SRS.

---

# 3. Specific Requirements

This section specifies the functional, usability, database, and constraint requirements for the e-commerce platform.  
Each requirement is uniquely identified and written to meet the criteria of being necessary, unambiguous, complete, singular, feasible, traceable, and verifiable.

---

## 3.1 Functions

# Functional Requirements Specification

## FR01 – User Registration
**Description:** The system shall allow users to create an account by providing a valid email address and a password that meets the defined security requirements.  
**Rationale:** Enables access to personalized features and persistent storage of user-related data.  
**Fit Criterion:** A user can complete the registration process, receive confirmation from the system, and subsequently log in using the created credentials to access their profile.  

---

## FR02 – User Login
**Description:** The system shall authenticate users by verifying their registered email and password to grant access to their account.  
**Rationale:** Ensures that only authorized users can access their personal information and customized functionalities.  
**Fit Criterion:** When a user enters valid credentials, the system grants access and displays the user dashboard; if credentials are invalid, the system displays an error message.  

---

## FR03 – Password Recovery
**Description:** The system shall provide a password recovery process that sends a reset link to the user’s registered email address.  
**Rationale:** Allows users to regain access to their account in case they forget their password.  
**Fit Criterion:** A user can request password recovery, receive a reset email, set a new password, and successfully log in with the updated credentials.  

---

## FR04 – Product Image Upload
**Description:** The system shall allow users to upload one image per product listing in JPG or PNG format, with a maximum file size of 10 MB.  
**Rationale:** The image is the main input for the AI-based listing generation.  
**Fit Criterion:** When a user uploads a valid file (format and size), the system stores it successfully; if the file does not meet requirements, the system displays an error message.  

---

## FR05 – AI-Based Listing Generation
**Description:** The system shall automatically generate a product title, description, tags, and category based on the uploaded image.  
**Rationale:** Reduces manual effort and speeds up product listing creation.  
**Fit Criterion:** After a valid image upload, the system generates and displays the complete set of listing data within a maximum of 5 seconds for files ≤ 10 MB.  

---

## FR06 – Manual Editing of AI Output
**Description:** The system shall allow users to edit any AI-generated content fields before publishing the product listing.  
**Rationale:** Provides flexibility and control over the final product details.  
**Fit Criterion:** After AI generation, the user can modify the title, description, tags, and category, and these changes are saved when publishing.  

---

## FR07 – Product Preview
**Description:** The system shall display a complete preview of the product listing, including all fields and the image, before publishing.  
**Rationale:** Allows users to review and ensure the quality of the listing before it becomes publicly visible.  
**Fit Criterion:** When accessing the preview function, the user sees the listing exactly as it will appear in the public storefront.  

---

## FR08 – Listing Publication
**Description:** The system shall publish the product to the public storefront once the user confirms the publication.  
**Rationale:** Makes the product accessible to visitors and potential buyers.  
**Fit Criterion:** Upon confirmation, the product appears in the public storefront and is visible in browsing and search results.  

---

## FR09 – Product Browsing
**Description:** The system shall allow any visitor to browse published product listings through a navigation interface showing product images and key details.  
**Rationale:** Enables visitors to discover products visually and in an organized manner.  
**Fit Criterion:** Visitors can scroll through the product list and open detailed product pages without logging in.  

---

## FR10 – Product Search
**Description:** The system shall allow visitors to search for published products by entering keywords that match the product title, description, or tags.  
**Rationale:** Improves users’ ability to find relevant products quickly.  
**Fit Criterion:** When a keyword is entered, the system displays only products containing matching terms in the searched fields, returning results in less than 2 seconds.  

## FR11 – Category Filtering
**Description:** The system shall allow visitors to filter published products by category.  
**Rationale:** Improves product discovery by enabling visitors to narrow down results based on their interests.  
**Fit Criterion:** When a visitor selects a category filter, the system displays only products belonging to that category within 2 seconds.  

---

## FR12 – User Profile Editing
**Description:** The system shall allow authenticated users to update their personal information and profile settings.  
**Rationale:** Ensures that users can maintain accurate and up-to-date information in their accounts.  
**Fit Criterion:** A user can modify profile details such as name, email, and password, and the changes are saved and reflected immediately after submission.  

---

## FR13 – Admin Dashboard
**Description:** The system shall provide administrators with an interface to manage user accounts and product listings.  
**Rationale:** Allows administrators to oversee platform activity and ensure compliance with platform policies.  
**Fit Criterion:** An administrator can access the dashboard, view all users and listings, and perform actions such as editing or removing content.  

---

## FR14 – Listing Deletion
**Description:** The system shall allow authenticated users to delete their own published product listings.  
**Rationale:** Gives users control over the visibility and management of their products.  
**Fit Criterion:** When a user confirms deletion, the listing is removed from the public storefront and no longer appears in search or browsing results.  

---

## FR15 – Image Validation
**Description:** The system shall validate uploaded product images to ensure they meet the allowed format (JPG or PNG) and size limit (≤ 10 MB) before processing.  
**Rationale:** Prevents processing errors and ensures compatibility with the AI service.  
**Fit Criterion:** If an uploaded file fails format or size validation, the system displays an error message and rejects the file.  

---

## FR16 – AI Service Integration
**Description:** The system shall send uploaded product images to the configured AI API for analysis and content generation.  
**Rationale:** Enables automated generation of product title, description, tags, and category from the image.  
**Fit Criterion:** Upon receiving a valid image, the system makes a request to the AI API and receives a structured response containing the generated listing data.  

---

## FR17 – Error Handling
**Description:** The system shall display clear error messages when listing creation fails due to AI service errors, invalid inputs, or system issues.  
**Rationale:** Helps users understand and resolve problems during listing creation.  
**Fit Criterion:** When a listing creation attempt fails, the system displays an error message describing the cause within 1 second of detection.  

---

## FR18 – Session Management
**Description:** The system shall maintain a secure session for authenticated users until logout or session timeout.  
**Rationale:** Ensures user data security while providing continuous access during active usage.  
**Fit Criterion:** After successful login, a user remains authenticated until they log out manually or the session expires after the configured idle time.  

---

## FR19 – Responsive Interface
**Description:** The system shall display all pages in an optimized layout for both desktop and mobile devices.  
**Rationale:** Improves usability and accessibility across different devices.  
**Fit Criterion:** When accessed on a desktop or mobile device, all pages render without broken layouts or hidden functionality.  

---

## FR20 – Activity Logging
**Description:** The system shall log all product creation, editing, and deletion events with user ID and timestamp.  
**Rationale:** Provides an audit trail for monitoring user activity and resolving disputes.  
**Fit Criterion:** Each product creation, edit, or deletion event is recorded in the system logs with the correct user ID, action type, and date-time information.  


---

## 3.2 Usability Requirements

## UR01 – Task Completion Time
**Description:** The system shall allow a user to create and publish a product listing in less than 3 minutes under standard conditions.  
**Rationale:** Reduces friction in the listing process, ensuring users can post products quickly.  
**Fit Criterion:** During usability testing, at least 90% of participants complete and publish a listing in under 3 minutes without assistance.  

---

## UR02 – Learnability
**Description:** New users shall be able to complete their first product listing without external help within 5 minutes.  
**Rationale:** Ensures that the system is intuitive for first-time users, reducing onboarding effort.  
**Fit Criterion:** In testing with new users, at least 80% successfully publish their first listing within 5 minutes without guidance.  

---

## UR03 – Accessibility
**Description:** The system shall comply with WCAG 2.1 AA accessibility guidelines.  
**Rationale:** Provides equal access to all users, including those with disabilities.  
**Fit Criterion:** Accessibility audits confirm conformance with all WCAG 2.1 AA criteria, and no critical accessibility issues remain unresolved.  

---

## UR04 – Error Rate
**Description:** The interface shall be designed so that the average rate of listing creation errors is less than 5% over 100 test cases.  
**Rationale:** Minimizes user frustration and increases successful listing creation rates.  
**Fit Criterion:** In controlled testing, the error rate for listing creation remains below 5% across at least 100 attempts by representative users.  

---

## UR05 – Language Support
**Description:** The system shall allow the interface language to be switched between at least English and Spanish.  
**Rationale:** Expands accessibility to a broader audience by supporting multiple languages.  
**Fit Criterion:** Users can change the interface language via a settings option, and all UI text updates immediately to the selected language.  
---

## 3.3 Logical Database Requirements

## DR01 – Product Data Storage
**Description:** The system shall store for each product: title, description, tags, category, image path, owner ID, creation date, and status.  
**Rationale:** Ensures all necessary product attributes are available for display, filtering, and management.  
**Fit Criterion:** Database schema includes fields for all listed attributes, and CRUD operations confirm data is correctly stored and retrieved.  

---

## DR02 – User Data Storage
**Description:** The system shall store for each user: unique ID, name, email, hashed password, profile data, and role.  
**Rationale:** Enables user authentication, authorization, and profile management.  
**Fit Criterion:** Database schema includes all listed user attributes, with passwords stored using secure hashing verified through inspection.  

---

## DR03 – Access Control
**Description:** The database shall enforce access control so that users can only modify their own listings.  
**Rationale:** Maintains data integrity and security by preventing unauthorized modifications.  
**Fit Criterion:** Access control tests confirm that attempts to modify another user's listing are rejected at the database or application level.  

---

## DR04 – Data Retention
**Description:** The system shall retain deleted listings for 30 days before permanent removal.  
**Rationale:** Allows recovery from accidental deletions and provides a buffer for moderation purposes.  
**Fit Criterion:** Deletion tests confirm listings remain in a recoverable state for 30 days before being permanently removed from the database.  

---

## DR05 – Relationship Constraints
**Description:** Each product shall be associated with exactly one user, and each user may have zero or more products.  
**Rationale:** Maintains a clear one-to-many relationship between users and products.  
**Fit Criterion:** Database enforces foreign key constraints so that each product references a valid user ID, and no product exists without an associated user.  

---

## 3.4 Constraints

## CR01 – API Integration Limitations
**Description:** The system shall use only the AI APIs approved by the development team during the design phase.  
**Rationale:** Ensures compatibility, licensing compliance, and consistent functionality.  
**Fit Criterion:** Review of system code and API configuration confirms only approved AI APIs are used.  

---

## CR02 – Browser Compatibility
**Description:** The system shall support the latest two versions of Chrome, Firefox, and Edge.  
**Rationale:** Ensures broad accessibility while minimizing legacy support costs.  
**Fit Criterion:** Functional testing confirms full feature compatibility on the latest two versions of each listed browser.  

---

## CR03 – Hosting Requirements
**Description:** The system shall be deployable on a standard Linux-based server with at least 4 GB RAM and 20 GB storage.  
**Rationale:** Guarantees predictable deployment environments and performance capacity.  
**Fit Criterion:** Deployment tests confirm the system runs successfully on a Linux server meeting the specified hardware requirements.  

---

## CR04 – Security Standards
**Description:** The system shall implement HTTPS for all client-server communications and follow OWASP top 10 security practices.  
**Rationale:** Protects data in transit and mitigates common security vulnerabilities.  
**Fit Criterion:** Security audit verifies HTTPS is enforced and OWASP top 10 recommendations are implemented.  

---

## CR05 – Privacy Compliance
**Description:** The system shall comply with GDPR regulations for user data management.  
**Rationale:** Ensures lawful processing and protection of personal data for users in applicable jurisdictions.  
**Fit Criterion:** Privacy policy, consent flows, and data management processes are reviewed and found to meet GDPR compliance requirements.  




# Video:

LINK del video: https://drive.google.com/file/d/15qMlCJBwOrnRiuKoFLwkJAjtdiHJAfXX/view?usp=sharing 

