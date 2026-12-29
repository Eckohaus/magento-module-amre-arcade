# Magento Module: AMRE Arcade

Frontend translation and integration layer for the Eckohaus commercial matrix. This Magento 2 module bridges server-side Fortran calculation execution from the **Angular Momentum Reaction Engine (AMRE)** with interactive frontend terminal and arcade views, wallet credits, and payment webhooks.

**Live URL:** https://arcade.kupu-home.com/fortran-calculation-motor

## Core Functionality
* **Visual Ledger:** Acts as an interactive schematic illustrating how formula-driven inputs and coordinates resolve into physical endpoints.
* **Frontend Integration:** Delivers targeted storefront and account views mapped to regional domains and compiled within custom `_extend.less` parameters.
* **Credits & Payment Bridge:** Manages customer wallet balances, checkout flows, and payment webhooks prior to authorizing server-side calculation requests.

## Build Logic & Fortran Integration
Heavy computation does not run inside the browser or directly inside PHP. Execution flows across three stages:
1. **Authorization & Credits (`Observer/CreditWalletOnInvoice.php` & `Model/Wallet.php`):** When an invoice is generated, credit balances are applied to the customer wallet using the declarative database schema (`etc/db_schema.xml`).
2. **Calculation Dispatch (`Controller/Amre/Calculate.php`):** The `arcade_cabinet.phtml` interface dispatches request parameters to the Magento controller, which forwards them to the server-side Fortran calculation motor (`https://arcade.kupu-home.com/fortran-calculation-motor`).
3. **Output & Rendering:** Results from the Fortran motor return to the customer terminal template (`amre_terminal.phtml`) for display.

## Directory Structure
```text
magento-module-amre-arcade/
├── Block/
│   ├── Arcade.php
│   └── Terminal.php
├── Controller/
│   ├── Amre/
│   │   └── Calculate.php               # Bridge to the Fortran calculation motor
│   └── Payment/
│       ├── Checkout.php
│       └── Webhook.php
├── Model/
│   ├── ResourceModel/
│   │   ├── Wallet/
│   │   │   └── Collection.php
│   │   └── Wallet.php
│   └── Wallet.php
├── Observer/
│   └── CreditWalletOnInvoice.php
├── etc/
│   ├── adminhtml/
│   │   └── system.xml
│   ├── frontend/
│   │   └── routes.xml
│   ├── acl.xml
│   ├── db_schema.xml
│   ├── events.xml
│   └── module.xml
├── view/frontend/
│   ├── layout/
│   │   └── downloadable_customer_products.xml
│   └── templates/
│       ├── account/
│       │   └── amre_terminal.phtml
│       └── arcade_cabinet.phtml
├── LICENSE
├── README.md
└── registration.php
```

## Licensing & Legal Status
This module operates under the **Eckohaus Proprietary Software License**.

> **Legal Notice:** Structural arrangements and architectural schemas for this repository are associated with formal software code registration filings with the **U.S. Copyright Office (USCO)**. Public visibility is maintained for ecosystem transparency. Unauthorized redistribution, replication, or commercial deployment is prohibited; see `LICENSE` for full terms.
