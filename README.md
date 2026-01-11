A Smart Integrated System for Optimizing Food Production, Storage & Distribution in Sri Lanka is a multi-tier, data-driven platform designed to improve national food security by connecting farmers, distributors, and government officers through a unified digital ecosystem. The system focuses on end-to-end visibility and optimization of the food supply chain, starting from cultivation and extending through storage, logistics, and regulatory oversight. Rice is used as the initial prototype crop, but the architecture is intentionally designed to scale for other essential food commodities in the future.
​

Project Overview
The platform digitizes the food supply chain by combining IoT-based field and warehouse monitoring, GPS-enabled vehicle tracking, and a role-based web application. Farmers record detailed cultivation information, distributors manage storage and transport operations, and government officers supervise approvals, pricing, and seasonal planning through a centralized system. This integrated approach aims to reduce post-harvest losses, improve transparency, and support data-backed decision-making at all levels of the food ecosystem.
​

Core Objectives
- Provide clear, real-time access to production, storage, and distribution information for all stakeholders.  
- Streamline and optimize production, storage, and logistics processes to reduce waste and improve efficiency.  
- Enable continuous monitoring of environmental conditions in warehouses and fields to minimize spoilage and quality degradation.  
- Support government agencies with tools for regulation, policy enforcement, yield forecasting, and price/season management.
  
​
Key Features
- Role-based web application: Separate, tailored interfaces for farmers, distributors, development officers, and administrators, each aligned with their responsibilities and workflows.
- Farmer module: Capture personal and registration details, farm locations, GPS coordinates, production capacity, cultivation methods, fertilizer/pesticide usage, harvest batches, and yield data.
- Distributor module: Manage warehouse profiles, capacity, temperature, humidity, stock levels, and vehicle fleets, including real-time GPS-based tracking of distribution routes.
- Government officer module: Oversee farmer and distributor registrations, approve or reject pending requests, manage seasons and reference prices, monitor warehouse approvals, and access summary dashboards of production and distribution metrics.
- Real-time monitoring: Use IoT sensors to track field conditions, storage environments (temperature, humidity), and live vehicle locations, enabling proactive intervention and risk mitigation.
- Reporting and analytics: Generate graphs and reports on production, inventory, logistics, and projected yields, supporting planning and policy decisions.
- User and request management: Centralized management of user accounts, roles, permissions, and pending approvals across all stakeholder types.
  
​
IoT and Hardware Layer
- AgroXpert FieldSense: Precision field monitoring prototype deployed in paddy fields to capture environmental parameters required for crop health and yield prediction.
- AgroXpert StoreGuard: Warehouse monitoring prototype that tracks temperature, humidity, and other critical storage conditions to reduce post-harvest losses.
- AgroXpert TrackFlow: Advanced vehicle tracking prototype that monitors the movement of distribution vehicles via GPS, improving route management and delivery transparency.
- Hardware stack: IoT nodes built using Arduino-based controllers and appropriate sensor modules integrated with the web platform via network interfaces for near real-time data ingestion.
  

System Architecture & Design
- Multi-tier architecture: Separation of concerns between presentation (web UI), application logic, and data storage ensures scalability and maintainability.
- Use case and ER modeling: Use Case Diagrams define interactions between farmers, distributors, development officers, and administrators, while Entity-Relationship Diagrams capture relationships among entities such as farms, harvests, warehouses, vehicles, seasons, and price configurations.
- Database design: Structured relational schema to store user details, farm data, harvest information, warehouse parameters, sensor readings, logistics records, and administrative configurations.
  
​
Technologies Used
- Frontend: React.js and Next.js for building responsive, component-based, and SEO-friendly user interfaces with role-based views.
- Backend / Server-side: Express.js used for server-side logic, API endpoints, and integration with the database and IoT data flows.
- Database: MySQL managed via phpMyAdmin for structured storage, querying, and administration of system data.
- IDE & tooling: Visual Studio Code for development, along with typical web development toolchains.
- Embedded & IoT: Arduino platform for sensor integration, data acquisition, and communication between field/warehouse devices and the central system.
  
​
Testing, Deployment, and Future Work
- Testing and QA: Unit, integration, and system testing carried out, with test case management and execution supported via an online tool (e.g., TestMonitor) for structured quality assurance.
- Deployment strategy: Phased deployment plan starting with pilot regions and rice as the primary prototype crop, then gradually expanding coverage, user base, and geographic scope.
- User training: Training programs for farmers, distributors, and officers to ensure effective adoption of the platform and its IoT components.
- Future enhancements: Scaling to additional staple crops, improving analytics (e.g., integrating more advanced forecasting models), extending IoT coverage, and refining logistics optimization to further reduce losses and strengthen resilience of Sri Lanka’s food system.


​
