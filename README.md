# Serverless PDF Processing Application

## Overview

This project is a serverless PDF processing system built using AWS services.

The application:
- Uploads PDFs
- Performs automated Benford’s Law analysis
- Stores results in S3
- Tracks job status in RDS (MySQL)
- Supports PDF merging, deletion, and page reordering

> Note: Source code is not publicly available as this project was developed as part of academic coursework. Architecture and design details are documented below.

---

## Architecture

User → API Gateway → Lambda → S3 → Triggered Lambda → RDS

This system follows an event-driven serverless architecture.

See: [Diagram](docs/architecture-diagram.pdf)

---

## Technologies Used

- AWS Lambda
- AWS API Gateway
- AWS S3
- AWS RDS (MySQL)
- AWS IAM
- Python
- pymysql
- pypdf

---

## Database Design

Two relational tables:

### users
- userid (Primary Key)
- username (Unique)
- pwdhash

### jobs
- jobid (Primary Key)
- userid (Foreign Key → users)
- status
- originaldatafile
- datafilekey
- resultsfilekey

Relational design ensures referential integrity between users and jobs.

---

## API Endpoints

GET /users  
GET /jobs  
POST /pdf/{userid}  
GET /results/{jobid}  
POST /reset  

### Extended Endpoints

POST /user_pdfs/{userid}/merge_pdfs/{jobid1}/{jobid2}  
POST /modify_pdf/{jobid}/delete_page/{page_number}  
POST /modify_pdf/{jobid}/move_page/{page_number}/to_page/{move_to_page_number}  

---

## Key Design Decisions

- Used Lambda layers to reduce dependency duplication
- Used event-driven S3 triggers for automation
- Chose RDS for relational consistency
- Used POST for file-modifying operations to align with REST principles

---

## Presentation

Full project walkthrough [presentation](docs/project-presentation.pdf) available
