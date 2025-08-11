# E-Commerce con IA Generativa
# Vision Board
[VisionBoard](https://eafit-my.sharepoint.com/:i:/g/personal/jayoungh_eafit_edu_co/EctdMAhjZ4FPjjLvL6tO4wgBHO-8w_muYjHFWwqteRH1hw?e=3cTYuH)
# 1. Introduction

## 1.1 Purpose

The purpose of this project is to develop a web-based e-commerce platform that leverages generative artificial intelligence to simplify and accelerate the process of creating product listings. It aims to assist both first-time and high-volume sellers by automating the generation of key listing elements—such as title, description, tags, and category—from a single uploaded image. By removing the need for manual content creation, the platform reduces technical barriers, saves time, ensures consistency, and empowers users to publish professional-quality product listings quickly and effortlessly.

## 1.2 Scope

The proposed system is a web-based e-commerce platform that leverages generative artificial intelligence to automate the creation of product listings. Its primary objective is to support users—especially individuals without experience in online sales—by simplifying the process of publishing products. By allowing users to upload a single product image, the system will automatically generate the necessary information (title, description, tags, category), thus eliminating the need for manual data entry or tedious manual upload of hundreds of product's descriptions .

### 1.21 Core Features

1. **User Management**: The system will include functionality for user registration, authentication, and profile management.
2. **AI-Based Product Publishing**:
   - Uploading a product image.
   - Automatic generation of title, description, tags, and categories using AI.
3. **Public Storefront**:
   - Display of all products in a browsable interface.
   - Product search and filtering by category or keyword.
     
### 1.22 Benefits

- Reduces the technical barriers to entry for selling online.
- Saves time and cognitive effort by automating content generation.
- Ensures consistency and quality in product listings.
- Enables users to publish products with a single image.

### 1.23 Limitations (Out of Scope for MVP)

- No integration with payment gateways (e.g., Stripe, PayPal).
- No shipping or logistics features.
- No order tracking or inventory management.
- No real-time chat or messaging between users.
- No mobile app (initial version is web-only and responsive).

This initial version will serve as a Minimum Viable Product (MVP) focused on validating the usefulness and usability of the core AI-powered publishing feature.

## 1.3 Target Group

The application is designed to serve two primary user groups:

1. **Non-technical individuals and first-time sellers**  
   Users who wish to sell products online but lack the technical expertise, time, or marketing skills to create appealing listings. This includes:
   - Small entrepreneurs and artisans
   - Informal sellers transitioning to digital platforms
   - Users unfamiliar with pricing strategies or product categorization

2. **High-volume sellers looking to optimize their workflow**  
   Users who manage a large number of products and need to automate repetitive tasks like writing descriptions, generating tags, and setting categories or prices. This includes:
   - Sellers with extensive inventories
   - Dropshippers and marketplace resellers
   - E-commerce managers seeking productivity tools

The system eliminates manual effort by automatically generating product titles, descriptions, tags, categories, and price suggestions from uploaded images. It enables both groups to publish products quickly and professionally, reducing time-to-market and improving listing quality with minimal input.

## 1.4 Needs

### 1.41 Solution Overview (Without AI for MVP):

The initial version of the application will not include AI-powered features. Instead, it will focus on delivering a lightweight, easy-to-use interface for creating and publishing product listings manually but efficiently.

The MVP will offer the following features:

- **Product Listing Form**: A clean and guided interface to manually enter product titles, descriptions, price, and category.
- **Image Upload**: Users can upload one or more images to visually represent their products.
- **Basic Templates**: Optional templates or suggestions for description structure to assist first-time sellers in formatting product details.
- **Preview Mode**: Ability to preview the listing before publishing, ensuring consistency and professionalism.
- **Web-Based Access**: Fully responsive web app accessible from mobile and desktop browsers.

This version is aimed at validating the following assumptions:

- Users will benefit from a simplified, distraction-free listing process.
- First-time sellers are willing to manually input data if guided intuitively.
- There is demand for a basic publishing tool, even without AI automation.

### 1.42 MVP Evaluation: KPIs
To assess whether the MVP is fulfilling its purpose, we define the following key performance indicators (KPIs):

- **Average time per listing:** Measures how quickly users complete a product listing through the guided interface.
- Target: ≤ 5 minutes.

- **Suggestion acceptance rate:** Indicates how often users adopt template-based description suggestions.
- Target: ≥ 30% adoption.

- **Image upload efficiency:** Measures how long it takes, on average, to upload each image during the listing process.
- Target: ≤ 2 seconds per image on stable connections.

- **Image upload capacity** – Ensures that users can upload a sufficient number of product images without issues.  
- Target: The system must support at least **20 images per listing** without failure or slowdown.


Feedback collected during the MVP phase will guide future improvements and help prioritize the introduction of AI-powered features.

The feedback collected during the MVP phase will help refine future iterations and prioritize the development of AI-powered listing automation in subsequent releases.

### 1.43 Bad vs Improved Product Listings (AI-Enhanced):

To highlight the value of our platform, here are brief examples of poorly written product listings and their improved versions using AI.

---

**❌ Original:**  
Nice phone. Used. Some scratches. Works fine.  
**✅ Improved:**  
Samsung Galaxy S10 – 128GB – Prism Black (Unlocked). In good condition with minor scratches. Fully functional, unlocked, and includes charger.

---

**❌ Original:**  
Shoes are gud, size 10 but maybe fits 9.5 too. not wore a lot  
**✅ Improved:**  
Nike Air Max 270 – Men’s Size 10. Lightly worn, clean, and comfortable fit for US 10 or 9.5. Ships in original box.

---

**❌ Original:**  
LAPTOP FOR SALE WORKS!!! NO RETURNS. SCREEN GOOD BATTERY OK  
**✅ Improved:**  
HP Pavilion 15” Laptop – 8GB RAM, 256GB SSD. Fully functional with good screen and battery. Windows 11 installed. Charger included.

---

These quick transformations show how AI can help sellers create clearer, more professional listings—boosting buyer trust and improving conversions.

## 1.5 Product

### 1.51 Comparison with Existing Applications

The core value proposition of our project lies in its integration of **generative AI** to automate the product listing process from a single image.

While many established e-commerce platforms such as **Shopify**, **Etsy**, or **Facebook Marketplace** allow users to list products, they require **manual input** of product information like title, description, category, and tags. This process can be:

- Time-consuming  
- Prone to inconsistency  
- Difficult for first-time sellers or non-technical users  

Some AI-powered tools like **CopyMonkey** or **Jasper AI** assist in generating product descriptions, but they operate as **external services**. Sellers still need to:

- Upload product data manually to their chosen platform  
- Use copy-paste workflows between tools  
- Have some understanding of SEO and content formatting  

Our system stands out by offering a **fully integrated, end-to-end solution**. Users only need to **upload an image**, and the platform will:

- 🔹 **Automatically generate** the title, description, tags, and category  
- 🔹 **Eliminate the need** for writing or formatting  
- 🔹 **Produce clean, uniform listings** with minimal effort  

Compared to existing applications, our platform provides a **frictionless, AI-driven workflow** that lowers the entry barrier for e-commerce and significantly improves efficiency—especially for sellers managing large inventories.

---

### 1.52 About the Project

Selling online can be overwhelming—especially for those who aren’t familiar with marketing, copywriting, or digital platforms. Our platform exists to change that.

The purpose of this project is to **make e-commerce accessible to everyone**, regardless of their technical background. We solve a common problem:  
> **Creating professional product listings takes time, effort, and skill—especially at scale.**

With our AI-powered tool, all you need is a **single image**. The system will handle the rest: generating a full product title, description, tags, and category in seconds.

Our vision is to **empower sellers with intelligent automation**, reducing barriers to entry and making online selling as easy as taking a photo. In future iterations, we aim to integrate **smart pricing suggestions**, **automated translation**, and even **visual quality checks**—all powered by AI.

Whether you're just starting or managing hundreds of listings, we’re here to help you sell smarter, faster, and with confidence.

**Welcome to the future of product publishing.**

---


# 2. Product and User Specifications

---


## 2.1 Product Perspective

The proposed e-commerce platform is a **standalone web application** built using **Django** and following **Service-Oriented Architecture (SOA)** principles.  
It integrates external **AI services via APIs** (such as Hugging Face or OpenAI) to process uploaded images and generate product listing details.  

The system is not a module of a larger application but can integrate with external tools in the future (e.g., payment gateways, inventory systems).  
It will be **responsive** and accessible through modern desktop and mobile web browsers.

**Interfaces:**
- **System Interfaces**: REST API endpoints for AI model communication and internal services.
- **User Interfaces**: Responsive web pages with forms for product creation, AI-generated suggestions, and product browsing.
- **Hardware Interfaces**: Runs on standard web hosting infrastructure; no specialized hardware required for end-users.
- **Software Interfaces**: Connects to AI APIs, image processing libraries, and the database via Django ORM.
- **Communications Interfaces**: HTTPS protocol for secure client-server communication.
- **Memory**: Optimized to handle image uploads up to 10 MB per file; server-side caching for AI responses.
- **Operations**: Users can create, edit, and publish product listings; administrators can manage platform content and user accounts.
- **Site Adaptation Requirements**: Requires configuration for deployment (database settings, API keys, and hosting environment).

---

## 2.2 Product Functions

Key functionalities of the system include:

1. **User Account Management** – Registration, login, profile management.
2. **Product Upload** – Upload product images through a web form.
3. **AI-Generated Listing** – Automatic creation of title, description, tags, category, and suggested price from an image.
4. **Manual Editing** – Ability to edit AI-generated details before publishing.
5. **Product Browsing** – Public store view with search and filters.
6. **Responsive UI** – Accessible on mobile and desktop devices.
7. **Admin Dashboard** – Manage users, listings, and platform settings.
8. **Data Storage** – Persist user and product data in the database.
9. **Preview Feature** – Review listings before publishing.
10. **Template Suggestions** – Provide optional text templates for manual entries.

---

## 2.3 User Characteristics

The system targets two main user groups:

- **Non-technical users and first-time sellers**:
  - Limited experience with online platforms or e-commerce.
  - Minimal or no knowledge of SEO, pricing, or product description writing.
  - Likely to use mobile devices for uploading and managing products.

- **High-volume sellers**:
  - Manage large inventories and need fast product listing creation.
  - May have prior e-commerce experience but want to save time through automation.
  - Comfortable with basic web tools but prefer minimal manual input.

The platform will be **accessible**, with a clear and simple interface suitable for varying levels of technical expertise.

---

## 2.4 Limitations

The MVP will **exclude** certain features to maintain focus on the core AI-assisted listing functionality:

- **Regulatory Policies**: No compliance with specific e-commerce regulations beyond standard security and privacy measures.
- **Hardware Limitations**: End-user devices must support modern web browsers; server must handle concurrent image uploads.
- **Interfaces to Other Applications**: No integration with external marketplaces or payment gateways in the first release.
- **Parallel Operation**: Not designed for multi-seller simultaneous editing of the same listing.
- **Audit Functions**: No advanced transaction logs in the MVP.
- **Control Functions**: Limited to administrative controls for content moderation.
- **Quality Requirements**: Target uptime ≥ 99% and AI-generated content accuracy ≥ 80% relevance.
- **Criticality**: Non-critical system; downtime affects usability but not safety.
- **Security Considerations**: Secure login and encrypted communication; no PCI data handling in MVP.
- **Physical/Mental Considerations**: Designed for standard cognitive load; no special accommodations for hardware accessibility beyond standard HTML5 compliance.

---

# 3. References

- **ISO/IEC/IEEE 29148:2011** – Systems and software engineering — Life cycle processes — Requirements engineering.
- Towards a New Template for the Specification of Requirements in Semi-Structured Natural Language – ResearchGate.  
  [https://www.researchgate.net/publication/339396006_Towards_a_new_template_for_the_specification_of_requirements_in_semi-structured_natural_language](https://www.researchgate.net/publication/339396006_Towards_a_new_template_for_the_specification_of_requirements_in_semi-structured_natural_language)
- Product Vision Board – E-Commerce with Generative AI. *(internal team resource)*
- Django Documentation – [https://docs.djangoproject.com/](https://docs.djangoproject.com/)
- Hugging Face API Documentation – [https://huggingface.co/docs](https://huggingface.co/docs)
- OpenAI API Documentation – [https://platform.openai.com/docs](https://platform.openai.com/docs)
