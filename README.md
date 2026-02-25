# Restaurant Management System with Integrated Allergen Consent

A web-based restaurant management system designed for small hotels and restaurants in Ireland, unifying core operational functions with an integrated allergen consent feature to improve both efficiency and customer safety.

## Overview

This project addresses fragmented service systems in small Irish hospitality venues by providing a unified platform for:
- **Table and service management** – Digital table status tracking and order coordination
- **Menu ordering** – Integrated dining interface with real-time order dispatch
- **Kitchen workflow** – Order management with allergen warnings for flagged dishes
- **Reservation system** – Digital booking and capacity management
- **Allergen consent capture** – Customer acknowledgment of allergenic ingredients at point of ordering

The system ensures compliance with Food Safety Authority of Ireland (FSAI) regulations requiring allergen information disclosure at point of sale while reducing accidental allergen exposure risks through documented consent capture.

## Problem Statement

Small Irish restaurants currently operate with:
- Fragmented, manual systems for table and order management
- Inconsistent allergen communication relying on staff memory
- Compliance gaps in allergen disclosure documentation
- Staff safety concerns around allergenic ingredient handling

## Key Features

- **Dual-interface design**: Separate role-based UIs for servers/service staff and kitchen/management
- **Allergen management**: Built-in ingredient tagging and dish allergen flagging
- **Compliance-ready**: Captures documented customer consent before order confirmation
- **Kitchen alerts**: Real-time allergen warnings for orders containing flagged items
- **Staff access control**: Role-based login with restricted data access (GDPR compliant)
- **Local data storage**: Relational database with encryption for sensitive customer information

## System Architecture

**MVC Framework:**
- **Model**: Relational database with tables for dishes, ingredients, orders, allergen consent, reservations, and staff
- **View**: Two web interfaces (server/service UI and kitchen/management UI)
- **Controller**: Order processing, allergen flagging, restaurant operations workflow

## Project Status

**Phase**: Requirements & Architecture Definition
**Timeline**: Agile development with May deadline
- Phase 1: Requirements gathering and data model design (Weeks 1-2)
- Phase 2: Core service and order management (Weeks 3-5)
- Phase 3: Allergen consent and kitchen workflow (Weeks 6-8)
- Phase 4: Pilot testing and refinement (Weeks 9-10)

## Documentation

- `proposal_plan.md` – Complete project proposal with detailed analysis
- `archive/` – Previous proposal versions

## Legal & Compliance

This system is designed with GDPR compliance and food safety regulations in mind:
- Clear customer data handling disclaimers
- Restricted access to allergen consent records
- Documented evidence of allergen disclosure for compliance
- Local data storage with encryption for sensitive fields

## Target Users

- **Servers & service staff** – Order entry with allergen awareness
- **Kitchen staff** – Order preparation with allergen warnings
- **Restaurant managers** – Menu and reservation management
- **Customers** – Clear allergen information and consent capture at ordering

---

*For detailed information on requirements analysis, background research, and implementation approach, see the full proposal in `proposal_plan.md`.*
