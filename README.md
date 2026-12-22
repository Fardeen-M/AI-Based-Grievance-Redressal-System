AI-Based Grievance Redressal System

Project Overview

The AI-Based Grievance Redressal System is a machine learning-based project designed to simplify complaint management in colleges and hostels.

The system allows students to submit grievances related to hostel facilities, electricity, food, academic infrastructure, and internet connectivity. Students can request a preferred resolution time of 12, 24, or 48 hours.

An AI model analyses the complaint and predicts its category. The administrator can review the complaint, accept or reject it, and update its status. Students can track their complaint progress using a unique complaint ID.

Project Link
https://www.kaggle.com/code/fardeen007/ai-based-grievance-redressal-system

Problem Statement

In many colleges and hostels, students face difficulties reporting problems and receiving timely updates about their complaints. Traditional complaint management methods may involve manual records, delayed communication, and a lack of transparency.

This project aims to provide an organised and AI-assisted approach to grievance management, helping students submit complaints and monitor their progress.

Objectives

- Simplify the grievance submission process.
- Automatically identify complaint categories using machine learning.
- Allow students to request a preferred resolution time.
- Enable administrators to accept or reject complaints.
- Provide complaint status tracking.
- Maintain organised grievance records.

Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data handling |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning |
| TF-IDF | Text feature extraction |
| Logistic Regression | Complaint classification |
| Kaggle Notebook | Development environment |

System Workflow

1. Student submits a grievance.
2. Student selects the requested resolution priority: 12, 24, or 48 hours.
3. The AI model analyses the complaint.
4. The system predicts the complaint category.
5. The administrator reviews the grievance.
6. The administrator accepts or rejects the complaint.
7. The administrator updates the complaint status.
8. The student tracks the complaint using the complaint ID.

Complaint Categories

The current demonstration model supports five categories:

- Hostel
- Electricity
- Food
- Academic
- Internet

Complaint Status

- Submitted
- Accepted
- Rejected
- In Progress
- Resolved

Machine Learning Approach

The project uses Natural Language Processing (NLP) techniques to classify student complaints.

TF-IDF (Term Frequency-Inverse Document Frequency):** Converts complaint text into numerical features.

Logistic Regression:** Predicts the category of a complaint based on its text features.

The dataset is divided into training and testing sets to evaluate the classification model.

Project Structure

AI-Based-Grievance-Redressal-System/
│
├── AI_Based_Grievance_Redressal_System.ipynb
├── Grievance_Redressal_Results.csv
└── README.md

How to Run

1. Open [Kaggle](https://www.kaggle.com/).
2. Create a new Python notebook.
3. Copy the project code into the notebook cells.
4. Execute the cells in sequence, starting from Cell 1.
5. Observe the AI complaint classification results.
6. Test the grievance submission, admin decision, and complaint tracking workflow.
7. Export the grievance report as a CSV file.

Expected Outcomes

- Automatic prediction of complaint categories.
- Student-selected resolution priority.
- Admin acceptance or rejection of grievances.
- Complaint progress tracking.
- Exportable grievance records.

Future Enhancements

- Student and administrator login authentication.
- Web-based student complaint submission portal.
- Dedicated administrator dashboard.
- Database integration for storing multiple complaints.
- Email or SMS notifications for status updates.
- Real-time complaint tracking.
- Improved AI classification using a larger real-world dataset.

Current Project Scope

This version is a Kaggle-based prototype using sample college and hostel grievance data. It demonstrates AI-based complaint classification and a basic grievance management workflow.

A complete multi-user web application with persistent database storage and live status tracking is planned as a future enhancement.

Conclusion

The AI-Based Grievance Redressal System aims to make college and hostel complaint management more organised, transparent, and accessible. By combining machine learning with an administrative workflow, the project provides a foundation for improving how student grievances are handled.



**Project Domain:** Artificial Intelligence | Machine Learning | Natural Language Processing

**Developed using:** Python and Kaggle Notebook
