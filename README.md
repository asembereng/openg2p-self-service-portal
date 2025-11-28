
<!-- /!\ Non OCA Context : Set here the badge of your runbot / runboat instance. -->
[![Pre-commit Status](https://github.com/OpenG2P/openg2p-self-service-portal/actions/workflows/pre-commit.yml/badge.svg?branch=17.0-develop)](https://github.com/OpenG2P/openg2p-self-service-portal/actions/workflows/pre-commit.yml?query=branch%3A17.0-develop)
[![Build Status](https://github.com/OpenG2P/openg2p-self-service-portal/actions/workflows/test.yml/badge.svg?branch=17.0-develop)](https://github.com/OpenG2P/openg2p-self-service-portal/actions/workflows/test.yml?query=branch%3A17.0-develop)
[![codecov](https://codecov.io/gh/OpenG2P/openg2p-self-service-portal/branch/17.0-develop/graph/badge.svg)](https://codecov.io/gh/OpenG2P/openg2p-self-service-portal)
<!-- /!\ Non OCA Context : Set here the badge of your translation instance. -->

<!-- /!\ do not modify above this line -->

# OpenG2P Self Service Portal

Beneficiary facing self service portal. Refer to [OpenG2P Docs](https://docs.openg2p.org).

## Features

### G2P Self Service Portal

The Self Service Portal enables beneficiaries to interact with social protection programs. Key features include:

#### Authentication & User Management
- **User Login**: Email/phone and password-based authentication
- **User Signup**: Registration with OTP verification via SMS/email
- **OAuth Integration**: Support for external authentication providers (e.g., MOSIP)
- **Password Reset**: Self-service password recovery

#### Dashboard
- **My Applications**: View all program applications with status tracking
- **Application Search**: Search applications by program name
- **Entitlements Overview**: Visual display (pie chart) of received vs pending entitlements
- **Quick Links**: Access to all programs, help, and FAQ sections

#### Program Management
- **Browse Programs**: View all available active programs with descriptions
- **Program Application**: Apply to programs through customizable forms
- **Multiple Submissions**: Support for multiple form submissions per program (configurable)
- **Application Tracking**: Track application status (Applied, Under Review, Completed, Rejected, Closed)
- **Submission History**: View all past submissions for a program

#### Entitlements & Payments
- **Entitlement Tracking**: View approved entitlement amounts
- **Payment Status**: Track payment amounts received
- **Program Status**: View enrollment status (Applied, Enrolled, Not Eligible)

#### Document Management
- **File Upload**: Upload supporting documents with program applications
- **Configurable File Size**: Admin-configurable maximum file size limits

#### User Profile
- **Profile View**: Display user information (name, email, phone, gender, date of birth)

#### Additional Pages
- **About Us**: Informational page about the portal
- **Contact Us**: Contact information and support
- **Help**: Assistance and guidance for users

#### Configuration
- **Custom Logo**: Configurable portal logo
- **ID Type Configuration**: Configure signup ID types
- **OTP Notification Managers**: Configure SMS/email notification providers for OTP delivery

### G2P Service Provider Portal

The Service Provider Portal enables service providers to manage reimbursement claims. Key features include:

#### Authentication
- **Service Provider Login**: Dedicated login for service providers
- **OAuth Integration**: Support for external authentication providers

#### Reimbursement Management
- **Voucher/Entitlement List**: View all entitlements assigned to the service provider
- **Claim Submission**: Submit reimbursement claims with voucher codes
- **Document Upload**: Attach supporting documents (e.g., statements of account)
- **Claim Status Tracking**: Track claim status (New, Applied, Approved)

#### Profile Management
- **Profile View**: Display service provider information (name, email, address, phone)

#### Additional Pages
- **About Us**: Informational page
- **Contact Us**: Contact information
- **Help**: Assistance and guidance

## Technical Features

- **Odoo 17.0 Compatible**: Built as Odoo modules
- **Website Integration**: Uses Odoo website framework for portal pages
- **Form Builder**: Custom form pages configurable through website page builder
- **Responsive Design**: Mobile-friendly interface
- **Internationalization**: i18n support for multiple languages

<!-- /!\ do not modify below this line -->

<!-- prettier-ignore-start -->

[//]: # (addons)

Available addons
----------------
addon | version | maintainers | summary
--- | --- | --- | ---
[g2p_self_service_portal](g2p_self_service_portal/) | 17.0.1.2.0 |  | G2P Self Service Portal
[g2p_service_provider_portal](g2p_service_provider_portal/) | 17.0.1.2.0 |  | G2P Service Provider Portal

[//]: # (end addons)

<!-- prettier-ignore-end -->

## Licenses

This repository is licensed under [MPL-2.0](LICENSE).

However, each module can have a totally different license, as long as they adhere to OpenG2P
policy. Consult each module's `__manifest__.py` file, which contains a `license` key
that explains its license.

----
<!-- /!\ Non OCA Context : Set here the full description of your organization. -->
