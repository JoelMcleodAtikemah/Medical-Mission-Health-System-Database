# Medical-Mission-Health-System-Database
A healthcare database system to centralize patient clinical data for research and operational efficiency.
A relational database designed to support clinical operations for a medical missions team. The system manages the full patient encounter lifecycle — from registration and vitals through diagnosis, prescriptions, lab results, and vaccination records.

#Overview
This project defines the schema and entity relationships for a health records system. It is built around a core Patient → Encounter model, where each clinical visit drives the collection of associated health data including vitals, lab work, medications, and prescriptions.
The ERD was designed with normalization in mind, separating concerns across dedicated tables to reduce redundancy and support clean querying across patient histories.

#Database Entities
Entity Description
Patients Core patient registry including demographics and home community
Encounters Individual clinical visits; the central hub of the data model
Vitals Physical measurements recorded per encounter (temp, BP, height, weight, MUAC)
Labs Lab records with type and result data tied to encounters
Medications Master list of available medications
Prescriptions Medication orders issued to patients, including dosage and clinic administration flag
Vaccines Master list of vaccines

#Key Relationships

A Patient can have many Encounters over time
Each Encounter generates associated Vitals and Lab records
Prescriptions link patients to Medications with dosage details
Vaccines are administered at encounters on a many-to-many basis


#Current Status
The schema is in active development. Known areas under refinement:

Explicit foreign key relationships between Labs/Vitals and Encounters
Provider/Staff entity for tracking who delivered care
Structured diagnosis fields (groundwork for future ICD code support)
Clarification of the referred_by field as a foreign key vs. free text


Tech Stack
Database: PostgreSQL
Diagramming: ERD designed using MS WORD
