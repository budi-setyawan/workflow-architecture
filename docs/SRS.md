Fiber Manufacturing Suite

Software Requirements Specification (SRS)

Version: 2.0

============================================================ 1.
INTRODUCTION
============================================================

The Fiber Manufacturing Suite is a modular manufacturing platform for
fiber optic cable production. The system replaces spreadsheet/VBA-based
operations with a process-centric Manufacturing Execution Platform.

Unlike traditional CRUD systems, this platform models manufacturing as a
graph of dependent process jobs and material genealogy.

============================================================ 2. BUSINESS
SCOPE ============================================================

Applications

-   Shared Platform
-   Engineering
-   Planning
-   Execution (MES)
-   Warehouse
-   Quality
-   Reporting
-   Administration

============================================================ 3. CORE
CONCEPTS ============================================================

Product A commercial item sold to customers.

Manufacturing Specification Defines how a product is manufactured.

Manufacturing Route A reusable workflow graph describing all
manufacturing steps.

Process Definition Defines one manufacturing operation such as:

-   Fiber Stranding
-   Cordage Extrusion
-   Cable Stranding
-   Outer Sheath Extrusion
-   Rewinding
-   Inspection
-   Packaging

Work Order A runtime instance of a Manufacturing Route.

Process Job A node inside a Work Order graph.

Process Run Actual execution of one Process Job.

Produced Material The physical output produced by a Process Run.

Material Genealogy Relationships between input and output materials.

============================================================ 4. SYSTEM
ARCHITECTURE
============================================================

Engineering ↓ Planning ↓ Execution ↓ Warehouse ↓ Quality ↓ Reporting

Shared services are used by every application.

============================================================ 5.
ENGINEERING ============================================================

Responsibilities

-   Product Master
-   Manufacturing Specifications
-   Manufacturing Routes
-   Process Definitions
-   Parameter Definitions
-   BOM
-   Machine Capabilities
-   Revisions

Requirements

-   Create products
-   Maintain revisions
-   Design reusable routes
-   Define process parameters
-   Define machine compatibility

============================================================ 6. PLANNING
============================================================

Responsibilities

-   Work Orders
-   Process Jobs
-   Scheduling
-   Machine Assignment
-   Operator Assignment
-   Material Reservation

Work Order Graph

A Work Order is represented as a Directed Acyclic Graph (DAG).

Each node is a Process Job.

Each edge represents dependency or material flow.

Example

Fiber Stranding | +—-+—-+ | | Extr A Extr B | | +—-+—-+ | Cable
Stranding | Sheathing | Inspection | Packaging

============================================================ 7.
EXECUTION (MES)
============================================================

Responsibilities

-   Execute Process Jobs
-   Record Process Runs
-   Record Parameters
-   Record Material Consumption
-   Produce Output Materials
-   Record Downtime
-   Record Events
-   Record Attachments

Each Process Run contains

-   Run Number
-   Work Order
-   Process Job
-   Machine
-   Operator
-   Shift
-   Start Time
-   Finish Time
-   Inputs
-   Outputs
-   Parameters
-   Status

============================================================ 8. PROCESS
RUN NUMBER ============================================================

Format

MachineCode-Year-Month-Day-Shift-OperatorCode-Sequence

Example

SZ01-2026-08-15-A-OP012-003

Sequence is unique per operator according to company rules.

============================================================ 9. MATERIAL
GENEALOGY ============================================================

Every Produced Material records:

-   Parent Materials
-   Producing Process Run
-   Child Materials

Example

12 Fiber Lots | Fiber Stranding | Ribbon Reel | Cordage Extrusion | 24F
Cordage | Cable Stranding | 192F Cable Core | Outer Sheath | Finished
Cable | Inspection | Packaging

The system shall support forward and backward traceability.

============================================================ 10.
WAREHOUSE ============================================================

Responsibilities

-   Material Master
-   Material Lots
-   Warehouses
-   Stock
-   Reservations
-   Receiving
-   Issuing
-   Transfers
-   Inventory Count

============================================================ 11. QUALITY
============================================================

Responsibilities

-   Inspection
-   Measurement
-   Defects
-   Corrective Actions
-   Certificates

============================================================ 12.
REPORTING ============================================================

Reports

-   Dashboard
-   Work Order Status
-   Machine Utilization
-   Material Consumption
-   Production History
-   Genealogy
-   Traceability
-   OEE
-   Yield

============================================================ 13.
ADMINISTRATION
============================================================

Responsibilities

-   Users
-   Roles
-   Permissions
-   Audit Log
-   Settings

============================================================ 14.
NON-FUNCTIONAL REQUIREMENTS
============================================================

-   NiceGUI user interface
-   SQLAlchemy ORM
-   SQLite for development
-   PostgreSQL for production
-   Python type hints
-   Modular architecture
-   Role-based security
-   Audit logging
-   Multi-process manufacturing support
-   Multi-machine support
-   Extensible workflow engine

============================================================ 15. FUTURE
ENHANCEMENTS
============================================================

-   PLC Integration
-   Barcode
-   QR Code
-   RFID
-   IoT Sensors
-   ERP Integration
-   AI Scheduling
-   Predictive Maintenance
-   Digital Twin
-   Multi-factory deployment

============================================================ 16.
ACCEPTANCE CRITERIA
============================================================

The system shall:

-   Support reusable Manufacturing Routes.
-   Instantiate Work Orders from route templates.
-   Represent Work Orders as dependency graphs.
-   Execute Process Jobs independently.
-   Track Process Runs using company run numbers.
-   Maintain complete material genealogy.
-   Support branching and merging manufacturing flows.
-   Allow new manufacturing processes without changing the core
    architecture.
