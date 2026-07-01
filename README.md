# OOP Hospital Management System

This project is a simple object-oriented Python hospital management system built as a Jupyter Notebook. It demonstrates how OOP concepts such as inheritance, encapsulation, and composition can be used to model a real-world hospital workflow.

## Project Overview

The system is designed to manage:
- Patients
- Doctors
- Appointments
- Bills
- Medical records

This makes it a beginner-friendly example of how classes and objects can represent real-world entities in software.

## Features

- Add and manage patients
- Add and manage doctors
- Book appointments between patients and doctors
- Store medical records privately inside each patient object
- Generate bills for patients

## What the Code Does

The notebook defines several classes:

### 1. Person
This is the base class.
- It stores common information such as the person's name and age.
- Both Patient and Doctor inherit from it.

### 2. Patient
This class represents a hospital patient.
- It inherits from Person.
- It has a unique patient ID.
- It contains a private list called medical history to store records securely.
- It can add records and retrieve them.

### 3. Doctor
This class represents a doctor.
- It also inherits from Person.
- It stores the doctor's specialization, such as Cardiologist or Neurologist.

### 4. Appointment
This class links a patient and a doctor for a specific date.
- It stores the patient, doctor, and appointment date.
- It has a method that returns appointment details.

### 5. Bill
This class creates a bill for a patient.
- It stores the patient and the amount.
- It has a method to generate the bill text.

### 6. HospitalSystem
This class acts as the main manager of the system.
- It stores lists of patients, doctors, and appointments.
- It provides methods to add patients, add doctors, and book appointments.

## OOP Concepts Used

### Inheritance
The Patient and Doctor classes inherit from the Person class.
This reduces duplicate code because both classes reuse the same basic attributes.

### Encapsulation
The medical history list is stored as a private attribute using double underscores.
This prevents direct access from outside the class and protects the data.

### Composition
The HospitalSystem class contains collections of patients, doctors, and appointments.
This shows how larger systems can be built from smaller objects.

### Polymorphism
The method get_details() is defined in the base class and can be used by subclasses in a consistent way.

## How the Program Works

When the program runs:
1. A HospitalSystem object is created.
2. A Patient and a Doctor are created.
3. The patient and doctor are added to the system.
4. An appointment is booked.
5. A medical record is added to the patient.
6. A bill is generated.

The output shows that the objects interact correctly and the system behaves like a simplified hospital management tool.

## How to Run

You can run the notebook in Jupyter Notebook or JupyterLab:

```bash
jupyter notebook
```

Then open the notebook file and run all cells.

## Future Improvements

Possible improvements for this project include:
- Adding a graphical user interface
- Saving data to a database
- Adding login authentication
- Supporting multiple appointments and billing records
- Expanding the system into a web application
