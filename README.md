Assignment: Inheritance in Python OOP
Student Information
Name: [Gabriel Sarkodie]

Course: [INTRODUCTION TO OBJECT ORIENTED PROGRAMING]

Date: 2nd July 2026

Project Overview
This repository contains an interactive Python assignment exploring Inheritance in Object-Oriented Programming (OOP), modeled around a campus management system for the University of Mines and Technology (UMaT).

Inheritance is a core pillar of OOP that allows a new class (child class) to adopt the attributes and methods of an existing class (parent class). This structure promotes code reusability, minimizes redundancy, and allows developers to maintain clean, scalable software systems.

Concepts Covered
This assignment demonstrates the implementation of a hierarchical class structure to manage different roles on campus using a base Person class:

Parent Class (Person): Establishes the foundational template for anyone on campus by defining common attributes (name, age) and a base display_info() method.

Child Classes (Student & Lecturer): Inherit core traits from the parent class while introducing unique, role-specific identifiers and behaviors like enroll_course() and teach_course().

The super() Function: Utilized within the child constructors to dynamically pass shared attributes back to the parent class initializer without duplicating code.

Method Overriding: Extends the parent's display_info() method inside the child class to append unique identification details seamlessly using super().
