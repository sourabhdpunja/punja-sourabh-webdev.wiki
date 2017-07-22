Group Members: Sourabh Punja, Prasad Tajane

Project Name : Healthcare management system

Project Statement:
     This project is an online healthcare management application that provides a Platform to doctor,patient and insurance agent to interact with each other. 
The Goal of the project is to create a website which fulfills the following tasks :: 
1. Patient can search doctors and book an appointment with the them. 
2. Patient can choose their insurance plan or contact insurance agents
3. Doctor can approve or cancel the appointments under him. 
4. Doctor can view the patients who have booked an appointment with him and see their profile information.   
5. Insurance agent can view which patients are currently under his insurance provided by him.
6. Insurance agent can create and modify Insurance plans.
7. Patient can rate, review and comment on the doctor profile.
8. Patient, Doctor and Insurance Agent can communicate with each other using a communicator. 

Domain Objects of this project are as follows:
1. Appointments
2. Person
3. Insurance Plan

Following are the Human Users of this application:
1. Doctor
2. Patient
3. Insurance Agent

Relationship between users:
1. Patient to doctor has a many to many relationship.
2. Patient to Insurance Agent has a many to one relationship.

Relationship between Domain and users:
1. Patient to appointment has a one to many relationship.
2. Doctor to appointment has a one to many relationship.  
3. Insurance agent to Insurance plan has a one to many relationship.  
4. Patient to Insurance plan has a one to many relationship.

Relationship between Domains:
1. Appointments and person has a many to many relationship.
2. Insurance Plan and person has a many to many relationship.

API to be used for this project is as follows:
1. https://developer.betterdoctor.com :: This Api provides the doctor information and insurance plan details. The Response given by this API is in JSON format.  