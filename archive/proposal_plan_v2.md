# Food Safety Management App — Project Proposal

## 1. Problem Statement / Scope

Small hotels and restaurants in Ireland currently lack transparent ingredient information systems and standardised allergen disclosure protocols at point of ordering. This creates significant risks: customers with allergies have no reliable access to detailed ingredient lists or allergen warnings; staff use inconsistent labelling practices; and businesses face legal liability and regulatory non-compliance.

**Scope:** This project develops a mobile-first web application to centralise ingredient management and provide real-time allergen transparency across small Irish hospitality venues. The system will serve three user groups (servers, customers, kitchen staff) with role-based workflows, capturing mandatory customer allergen acknowledgments with digital timestamps and creating inspection-ready audit trails for ingredient sourcing and order records.

---

## 2. Background Research

[*Include discussion of:*
[] Owens Law 
[x] Current food safety regulations in Ireland (Food Safety Authority of Ireland standards, allergen labelling regulations)
[x] Existing industry practices in small hospitality venues (current gaps, manual systems, compliance challenges)
[] Regulatory frameworks: GDPR requirements for customer data, allergen disclosure standards, hospitality industry compliance burden


*Research will inform design choices, regulatory compliance, and pilot venue selection.*]

---

## 3. Description of Data Set

### Short Overview of Data Sets Needed for Solution

No existing datasets are available to inform the solution, as ingredient inventories, supplier relationships, and allergen profiles are highly business-specific to each venue. However, by engaging with stakeholders during the requirement analysis phase and working closely with one of our pilot venues, we can confidently create representative example datasets. These datasets will reflect realistic ingredient sources, supplier relationships, menu compositions, and customer interaction patterns from the pilot venue, allowing the system to be tested against authentic operational scenarios while remaining generalizable across other small Irish hospitality venues.

### Core Data Entities

The system will maintain and synchronise the following core data entities:

**Food Safety & Ingredient Management:**
- **Ingredients:** name, source, allergen profile (major allergens: peanuts, tree nuts, milk, eggs, soy, wheat, fish, shellfish, sesame), batch identifier, supplier, sourcing date, expiry, certifications
- **Dishes:** name, recipe (ingredient list with quantities), derived allergen summary, preparation notes, visual allergen badges
- **Suppliers:** name, contact, certifications, audit history, recall history
- **Consent Records:** customer allergen acknowledgments, order-level sign-offs, digital timestamps, opt-in/opt-out for data retention
- **Audit Logs (Allergen):** all changes to ingredients/suppliers, who made the change, when, reason, approval chain for substitutions

**Restaurant Operations:**
- **Tables:** table number, capacity, status (occupied/free/reserved), venue assignment
- **Menus:** menu items, pricing, availability, category grouping, dietary tags
- **Orders:** customer table/identifier, dishes ordered, timestamp, server identifier, order status (pending/cooking/ready/served), payment status, allergen sign-offs linked
- **Kitchen Tickets:** order items sent to kitchen, preparation status, allergens flagged, dish prep notes
- **Reservations:** customer name, party size, time, contact, special requests, venue assignment
- **Staff/Customer Identities:** secure login credentials, role assignment (server, kitchen, manager, customer), venue assignment, shift records
- **Payments:** invoice records, transaction amounts, payment method, timestamp

All data stored locally in a relational database with encrypted sensitive fields (personal data, allergen records, payment info). Cloud backup (AWS) syncs non-personal operational data with per-login access controls; personal data GDPR-segregated with audit trails.

---

## 4. Analysis to be Undertaken

The requirement analysis for the project will be broken into three separate stages with each stage progressing from information gathered and feedback from the previous stages.

The first stage would be to research the systems and software currently used within small Irish hospitality venues for food safety and POS management. Learning about what each system does for the business and the gaps in allergen management will help identify the criteria the system will need to meet. Understanding existing workflows and pain points will inform the overall design direction.

The next stage will be to hold interviews and then brainstorming sessions with each of the stakeholders and heads of departments within pilot venues. This will help in identifying specific needs for individual businesses, allowing the system to be specifically tailored to the needs of each company. These sessions will clarify regulatory compliance requirements and operational priorities across kitchen, front-of-house, and management teams.

The final stage would be a combination of 1-1 interviews with staff members about their specific roles in the venue and how we can make their jobs both easier and more efficient for the business. This can include questionnaires and observations made by staff about improvements which can be made. This would then be followed by having focus groups for each department including kitchen staff, servers, and management. The focus groups will be beneficial to find ways to automate processes that are not currently automated and to pinpoint requirements related to specific job roles, particularly around allergen disclosure and customer interaction points.

---

## 5. Solution Overview

**System Architecture:**
The solution is an integrated restaurant management platform with embedded food safety workflows. It unifies table management, menu ordering, kitchen operations, and customer service with mandatory allergen transparency and digital consent capture at all decision points.

- Market opportunity: number of small venues across Ireland, adoption barriers, potential for national rollout

**MVC Architecture:**

**Model (Data Layer):**
- Relational schema linking ingredients and allergen data to dishes, orders, and customer records
- Unified data model supporting both operational workflows (reservations, table status, orders, payments) and food safety workflows (ingredient traceability, allergen flags, customer consent)
- Encrypted storage for sensitive fields; GDPR-segregated personal data with audit trails
- Local-first design with secure cloud backup (AWS) for sync and disaster recovery

**View (User Interfaces):**
Three mobile/web UIs tailored to user roles and contexts:
1. **Server/POS Interface** – Table management, live menu display with allergen badges on each dish, order entry with real-time allergen pop-ups for flagged items, digital customer consent capture (checkboxes/sign-off) before order confirmation, kitchen ticket dispatch
2. **Customer-Facing Interface** – Reservation booking, menu browsing with allergen filters and detailed ingredient breakdowns, interactive allergen acknowledgment form (mandatory before adding flagged items to cart), order review with final consent confirmation, order status tracking
3. **Kitchen & Management Interface** – Ingredient sourcing and supplier management, batch label generation with allergen tags, kitchen tickets with allergen warnings and prep instructions, order audit logs with allergen disclosure records, supplier recall/alert workflows, exportable traceability and compliance reports, staff and reservation dashboards

**Controller (Business Logic):**
- Order processing: validate dish-order workflow, auto-trigger allergen pop-ups for flagged dishes, enforce mandatory customer consent capture, log all allergen acknowledgments with timestamps
- Allergen management: derive allergen profiles from ingredients, flag high-risk dishes, generate real-time alerts on supplier changes or recalls, manage ingredient substitutions with allergen re-validation
- Restaurant operations: table status management, reservation workflows, payment processing, staff access controls by role and venue
- Compliance & reporting: generate inspection-ready traceability reports, customer consent audit trails, allergen incident logs, regulatory compliance summaries

**Key Integration:**
Allergen safety is not isolated—it flows through every order interaction. When a server takes an order (MVC View 1), the system presents allergen pop-ups (triggered by Controller logic); customers confirm understanding via digital consent form (Controller logs this); kitchen receives tickets with allergen warnings (View 3); managers can export signed consent records alongside operational orders.

This dual-purpose design drives adoption: venues gain a unified POS/management system while embedding mandatory food safety workflows into daily operations.

---

## 6. Legal, Social, Ethical, Sustainability, and Health & Safety Considerations

**Legal Compliance:**
- Allergen labelling must comply with Irish Food Safety Authority regulations and EC Regulation 1169/2011
- Customer consent and data handling must meet GDPR requirements (lawful basis, explicit opt-in, right to deletion)
- Audit trail documentation must satisfy food safety inspection standards and incident liability requirements

**Ethical & Social:**
- Prioritises vulnerable users (customers with severe allergies) and equity in information access
- Empowers staff with training and tools to prevent allergen-related harms
- Transparent data use: customers retain control over personal allergen data; explicit consent required for retention

**Health & Safety:**
- Core objective is preventing allergen-related incidents; success = zero allergen escalations in pilot
- Ingredient traceability supports rapid response to supplier recalls
- Digital sign-offs provide evidence of customer acknowledgment and liability protection for venues

**Sustainability:**
- Digital ingredient tracking reduces paper waste; supplier audit trails reduce unnecessary stock rotation
- Multi-venue deployment from single codebase reduces environmental impact of custom systems

---

## 7. Project & Risk Management Considerations

**Project Timeline:**
1. Requirements & stakeholder interviews (4 weeks)
2. Data model and MVC design (3 weeks)
3. Core feature development (8 weeks)
4. Pilot deployment and refinement (6 weeks)
5. Regulatory compliance documentation and training (4 weeks)
6. Total: ~25 weeks to pilot-ready MVP

**Key Risks & Mitigation:**
- *Staff adoption resistance:* Mitigate with hands-on training, early feedback loops, simplified UX
- *Customer sign-off fatigue:* Mitigate with streamlined digital capture, clear visual design, opt-remember features
- *Data synchronisation failures:* Mitigate with offline-first design, conflict resolution logic, regular backup testing
- *Regulatory interpretation gaps:* Mitigate with early consultation with Food Safety Authority and legal review
- *Pilot venue instability:* Mitigate by selecting stable, committed partners and offering on-site support

**Success Metrics:**
- >95% customer sign-off completion rate in pilot
- Zero allergen-related incidents in participating venues
- Inspection-ready audit trail documentation
- Positive staff and customer feedback; readiness for national rollout

---

## 8. Presentation, Spelling, Grammar, and References

[*Ensure all claims supported by references to relevant regulations, industry research, and pilot findings as they emerge. Maintain consistent terminology and formatting.*]
