# Architecture

## Basic Workflow
1. Input -  CLI/GUI
2. Indetify request requirements and associated data - Application Services
3. Instruct repositories to pull appropriate data - Application Services
4. Process Request (make changes to data or route data to CLI) - Application Services
5. Send Changes to stored Data - Repositories
6. Store Data in a defined format - Infrastructure
7. Definition and enforcement of different data formats (notes, tasks etc.) and rules of changes associated with it- Domain
8. Output - CLI/GUI