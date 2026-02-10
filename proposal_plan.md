# Restaurant Management System with Integrated Allergen Consent — Project Proposal

## 1. Problem Statement / Scope

Small hotels and restaurants in Ireland operate with fragmented systems for table management, ordering, and customer service. Additionally, many venues struggle to consistently communicate allergen information to customers at point of ordering, creating both customer safety risks and compliance gaps. Staff currently rely on manual processes and memory to communicate allergen information.

**Scope:** This project develops a web-based restaurant management system that unifies core service and operational functions (table management, menu ordering, kitchen workflow, reservations) with an integrated allergen consent feature. The system captures customer allergen acknowledgments at point of ordering and presents staff with allergen warnings for flagged dishes, addressing both operational efficiency and customer safety in a practical, implementable POC.

---

## 2. Background Research

The current food safety regulations in the Republic of Ireland are governed by the Food Safety Authority of Ireland (FSAI) and in Northern Ireland it is the Food Standards Agency (FSA NI). As the Rep. of Ireland is in the EU the FSAI enforces EU food safety legislation (Ref2).
All business are expected to have a general implementation of procedures based on the HACCP principles, together with the application of good hygiene practice, should reinforce food business operators' responsibility (Ref4).
The FSAI introduced the additional SI regulations in 2013 which requires written allergen information that must be provided at either the point of presentation, point of sale or point of supply. This information should be freely available without the customer needing to ask for it and must be easily located and accessible before the sale or supply of the food (Ref5). However this information can be provided as a number or symbol system on a menu or through an allergen matrix therefore it may not be easily understood and obvious to all customers. 

[*Include discussion of:*
[] Owen's Law
[] Current service systems and restaurant management software used in small Irish hospitality venues
[x] Existing industry practices in small hospitality venues (manual workflows, current operational gaps)
[x] Current allergen disclosure practices and challenges (informal communication, consistency issues)
[] GDPR and data privacy requirements for collecting customer allergen data
[] User needs: interviews with servers, managers, and customers about pain points with current systems

*Research will inform core system design, user interface requirements, and feature prioritisation for the POC.*]

---

## 3. Description of Data Set

### Short Overview of Data Sets Needed for Solution

No existing datasets are available as restaurant operations, menus, and allergen information are business-specific to each venue. During the requirement analysis phase, working with a pilot venue will allow us to create realistic example datasets reflecting typical small restaurant operations—table layouts, menu items, ingredient allergen tags, and staff/customer data. These datasets will enable testing the POC against authentic operational scenarios and validate the feasibility of the system design.

* Maybe:
All data stored locally in a relational database with basic encryption for sensitive fields (customer names, payment info). Future versions could implement cloud backup and advanced GDPR compliance features.

---

## 4. Analysis to be Undertaken

The requirement analysis for the project will be broken into three separate stages with each stage progressing from information gathered and feedback from the previous stages.

The first stage would be to research the systems and software currently used within small Irish hospitality venues for food safety and service management. Learning about what each system does for the business and the gaps in allergen management will help identify the criteria the system will need to meet. Understanding existing workflows and pain points will inform the overall design direction.

The next stage will be to hold interviews and then brainstorming sessions with each of the stakeholders and heads of departments within pilot venues. This will help in identifying specific needs for individual businesses, allowing the system to be specifically tailored to the needs of each company. These sessions will clarify regulatory compliance requirements and operational priorities across kitchen, front-of-house, and management teams.

The final stage would be a combination of 1-1 interviews with staff members about their specific roles in the venue and how we can make their jobs both easier and more efficient for the business. This can include questionnaires and observations made by staff about improvements which can be made. This would then be followed by having focus groups for each department including kitchen staff, servers, and management. The focus groups will be beneficial to find ways to automate processes that are not currently automated and to pinpoint requirements related to specific job roles, particularly around allergen disclosure and customer interaction points.

---

## 5. Solution Overview

**System Architecture:**
The solution is a web-based restaurant management system that unifies core operational functions (table management, service ordering, kitchen workflow, reservations) with an integrated allergen consent feature. Allergen information and consent capture are embedded at the point of ordering to provide both staff visibility and customer acknowledgment of allergenic ingredients.

**MVC Architecture:**

**Model (Data Layer):**
- Relational database schema for tables, menus, dishes, ingredients, orders, reservations, staff, and customer allergen consent records
- Ingredients table includes allergen flags for major allergens
- Orders linked to allergen consent records (customer acknowledgment timestamp)
- Local data storage with basic encryption for sensitive fields

**View (User Interfaces):**
Two web UIs tailored to user roles:
1. **Server/Service Interface** – Table management, menu display with allergen badges on dishes, order entry with allergen pop-up warnings for flagged items, digital customer allergen consent capture (checkbox/acknowledgment) before order confirmation, kitchen ticket dispatch
2. **Kitchen & Management Interface** – Menu and ingredient management (adding dishes and allergen tags), viewing active orders with allergen flags highlighted, staff login and role management, reservation and table status overview

**Controller (Business Logic):**
- Order processing: table and order workflow management, trigger allergen pop-ups when a server attempts to add a flagged dish to an order, enforce customer allergen consent capture before order confirmation
- Allergen management: link ingredients to dishes, flag dishes that contain major allergens, display allergen information to staff and customers
- Restaurant operations: table status management, reservation workflows, basic payment tracking, staff role-based access control

**Key Integration:**
Allergen information is integrated into the core workflow. When a server takes an order, the system flags dishes with allergens and prompts the customer for explicit acknowledgment before confirming the order. Kitchen staff see allergen warnings on active orders. This ensures allergen awareness is part of normal operations without requiring separate systems or workflows.

---

## 6. Legal, Social, Ethical, and Health & Safety Considerations

The most important aspect of our legal and ethical requirements will be considering and abiding by GDPR regulations (Information Commissioners Office, 2023). We will provide a clear disclaimer informing customers how their allergen consent data will be handled and assuring them their personal data will not be sold to third parties. Developing security restrictions will limit access to customer allergen consent records to authorized staff members (managers, servers, kitchen staff). Different logins for each staff member will ensure they access only necessary information, protecting customer data security. Customer consent capture provides documented evidence of allergen disclosure, addressing compliance while prioritising customer safety and reducing accidental allergen exposure risks.

---

## 7. Project & Risk Management Considerations

**Project Timeline & Approach:**
With a May deadline, this project requires strict prioritization and iterative development. Rather than a traditional waterfall approach, an Agile/iterative methodology will be used to deliver core functionality in phases and gather feedback early.

**Phase 1 (Weeks 1-2):** Requirements gathering and data model design
**Phase 2 (Weeks 3-5):** Core service and order management features
**Phase 3 (Weeks 6-8):** Allergen consent integration and kitchen workflow
**Phase 4 (Weeks 9-10):** Pilot testing, bug fixes, and refinement

A Gantt chart will track dependencies and resource allocation, ensuring parallel workstreams (e.g., UI development and database design) occur simultaneously where possible. Features will be prioritized as: (1) Table and order management, (2) Allergen flagging and consent capture, (3) Reservation system, (4) Management dashboard.

**Key Risks & Mitigation:**
- *Staff adoption:* Mitigate with hands-on training and simplified interface
- *System integration with existing venue operations:* Mitigate with close collaboration during pilot
- *Allergen data accuracy:* Mitigate by working with venue staff to carefully map menu items to allergens
- *Timeline pressure:* Mitigate by focusing on MVP features first; defer nice-to-have features to future work

**Success Metrics for POC:**
- System successfully manages table, order, and reservation workflows
- Allergen pop-ups trigger correctly for flagged dishes
- Customer allergen consent is captured and recorded
- Staff finds the system usable during pilot testing
- Positive feedback from pilot venue stakeholders

---

## 9. Presentation, Spelling, Grammar, and References

[*Ensure all claims supported by references to relevant industry research and pilot findings as they emerge. Maintain consistent terminology and formatting.*]
