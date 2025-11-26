#  Java Grade Calculator (GUI)  
A Java Swing–based GUI application that calculates students’ final grades using **exam weights** (e.g., midterm %, final %), **exam scores**, and applies a passing threshold to determine whether the student passes the course.

The interface is enhanced with **FlatLaf** for a modern look and uses a CSV file to load sample student records.

---

##  Overview

This project demonstrates a clean and functional **Java GUI** application that:

- Takes **exam percentages** (e.g., Midterm 40%, Final 60%)
- Takes **student exam scores**
- Computes **final weighted grade**
- Determines **pass / fail** status based on a threshold
- Loads sample data from a CSV file
- Uses **FlatLaf** for a modern Swing UI
- Runs using `.java` source or `.class` compiled files

The goal is to build an intuitive tool that helps instructors or students quickly calculate course outcomes.

---

##  Project Structure

The project follows a clear folder structure:

java_GPA_Calc_withGui/
│
├── GPA_Calc.java # Main GUI application (logic + UI)

├── GPA_Calc.class # Compiled version

├── GPA_Calc$1.class # Inner class

├── GPA_Calc$2.class # Inner class

├── GPA_Calc$CustomCellRenderer.class

│
├── ders_kayitlari.csv # (Optional) Example dataset for student records
│

└── libs/

    └── flatlaf-3.6.2.jar # UI library for modern styling



Example:

- Midterm weight: 40%  
- Final weight: 60%  
- Midterm score: 70  
- Final score: 85

inal_grade = (70 × 0.40) + (85 × 0.60) = 79

##  GUI Features

- Swing-based interface  
- Modern FlatLaf Theme  
- Clean, readable layout  
- Input validation for weights and scores  
- Instant calculation  
- Colored results (optional custom renderer)  
- CSV reading support for demonstrating stored records  

