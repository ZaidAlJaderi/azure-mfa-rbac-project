Azure MFA & RBAC Security Project

A hands-on project demonstrating identity security, least privilege, and access control in Microsoft Azure.

# Project Overview #

This project demonstrates how Multi-Factor Authentication (MFA) and Role-Based Access Control (RBAC) work in a real Azure environment. A test user was created in Entra ID, assigned roles, and validated through practical testing on a virtual machine.

The project showcases:

MFA activation and usage

Entra ID user creation

Resource Group creation

VM deployment

RBAC role assignment

Least privilege validation

Log analysis for access attempts

Full walkthrough is available in the uploaded document.

# Identity & Access Features Used #

MFA

Implemented for strong authentication across Azure services.

RBAC Roles

Two key roles tested:

Reader – Can view resources but cannot make changes

Contributor – Can modify and manage resources

# Validation Through Testing #

Attempting to restart a VM as Reader → Access denied (expected)

Restarting the VM as Contributor → Success

Log evidence confirms RBAC working as intended

Screenshots of all steps are available in the /screenshots/ folder.

# Purpose of This Project #

This project demonstrates practical skills in:

Azure administration

Identity & access management (IAM)

MFA implementation

RBAC least privilege

Security validation & documentation

It complements hands-on SOC/Blue Team work by showing strong cloud security fundamentals.

# Author #

Zaid Al Jaderi
Cybersecurity student graduating in May
Azure • Security • Identity • Blue Team
