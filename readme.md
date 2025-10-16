####
## CerroAltoDigital: A Standalone HTML5 Application
## Overview

This project is a standalone HTML5 application built using SAP Business Technology Platform (BTP) services. It runs on a dedicated application router and leverages the HTML5 Application Repository, XSUAA (Authentication & Authorization), and Destination Service for secure and scalable deployment within the SAP BTP Cloud Foundry environment.

The application demonstrates how a standalone HTML5 app can be hosted, secured, and accessed through a managed router without relying on the SAP Launchpad or other shell environments.

## Purpose

This project serves as a template for building and deploying standalone HTML5 applications for CerroAltoDigital. It provides the foundation to:

Host modern HTML5 or SAPUI5 apps in SAP BTP.

Integrate secure authentication via XSUAA.

Connect to external services using the Destination service.

Deploy through Cloud Foundry as a multi-target application (MTA).

Welcome Message

When deployed successfully, the application will display the message:

Welcome to CerroAltoDigital Hello!

## Deployment

This application can be built and deployed to SAP BTP using the standard MTA process.
Example:

npm install
npm run build
cf deploy mta_archives/cerroaltodigital-hello_1.0.0.mtar


Once deployed, open the application router URL from your Cloud Foundry space to view the app.
