# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
Add code here
```
class Details:
    def __init__(self):
        self.name = ""
        self.age = 0

    def getName(self):
        self.name = input("Enter name: ")

    def getAge(self):
        self.age = int(input("Enter age: "))


class Employee(Details):
    def __init__(self):
        super().__init__()
        self.employee_id = ""
        self.department = ""

    def getEmployeeDetails(self):
        print("--- Enter Employee Details ---")
        self.getName()
        self.getAge()
        self.employee_id = input("Enter employee ID: ")
        self.department = input("Enter department: ")

    def displayEmployeeDetails(self):
        print("\nEmployee Details:")
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")
        print(f"Employee ID: {self.employee_id}")
        print(f"Department: {self.department}")


class Patient(Details):
    def __init__(self):
        super().__init__()
        self.patient_id = ""
        self.disease = ""

    def getPatientDetails(self):
        print("\n--- Enter Patient Details ---")
        self.getName()
        self.getAge()
        self.patient_id = input("Enter patient ID: ")
        self.disease = input("Enter disease: ")

    def displayPatientDetails(self):
        print("\nPatient Details:")
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")
        print(f"Patient ID: {self.patient_id}")
        print(f"Disease: {self.disease}")


# Create objects and collect/display details
emp = Employee()
emp.getEmployeeDetails()

pat = Patient()
pat.getPatientDetails()

emp.displayEmployeeDetails()
pat.displayPatientDetails()
```
## Sample Output
```
--- Enter Employee Details ---
Enter name: Kiran
Enter age: 30
Enter employee ID: EMP101
Enter department: Engineering

--- Enter Patient Details ---
Enter name: Meera
Enter age: 45
Enter employee ID: PAT202
Enter disease: Fever

Employee Details:
Name: Kiran
Age: 30
Employee ID: EMP101
Department: Engineering

Patient Details:
Name: Meera
Age: 45
Patient ID: PAT202
Disease: Fever
```

## Result
A Python program demonstrating hierarchical inheritance was written using the base class Details and two derived classes (Employee and Patient) to input and display their respective records.
