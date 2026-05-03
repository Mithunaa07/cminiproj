#include <iostream>
#include <queue>
#include <string>
using namespace std;

// Structure for student details
struct Student {
    int regNo;
    string name;
    string exam;
};

// Queue declaration
queue<Student> regQueue;

// Function to add student
void addStudent() {
    Student s;
    cout << "\nEnter Registration Number: ";
    cin >> s.regNo;
    cin.ignore();
    cout << "Enter Name: ";
    getline(cin, s.name);
    cout << "Enter Exam Name: ";
    getline(cin, s.exam);

    regQueue.push(s);
    cout << "Student Registered Successfully!\n";
}

// Function to display queue
void displayQueue() {
    if (regQueue.empty()) {
        cout << "\nQueue is empty!\n";
        return;
    }

    queue<Student> temp = regQueue;

    cout << "\n--- Registration Queue ---\n";
    while (!temp.empty()) {
        Student s = temp.front();
        cout << "RegNo: " << s.regNo 
             << ", Name: " << s.name 
             << ", Exam: " << s.exam << endl;
        temp.pop();
    }
}

// Function to process (remove) student
void processStudent() {
    if (regQueue.empty()) {
        cout << "\nNo students to process!\n";
        return;
    }

    Student s = regQueue.front();
    regQueue.pop();

    cout << "\nProcessing Student:\n";
    cout << "RegNo: " << s.regNo 
         << ", Name: " << s.name 
         << ", Exam: " << s.exam << endl;
}

// Function to search student
void searchStudent() {
    if (regQueue.empty()) {
        cout << "\nQueue is empty!\n";
        return;
    }

    int regNo;
    cout << "\nEnter Registration Number to search: ";
    cin >> regNo;

    queue<Student> temp = regQueue;
    bool found = false;

    while (!temp.empty()) {
        Student s = temp.front();
        if (s.regNo == regNo) {
            cout << "\nStudent Found:\n";
            cout << "RegNo: " << s.regNo 
                 << ", Name: " << s.name 
                 << ", Exam: " << s.exam << endl;
            found = true;
            break;
        }
        temp.pop();
    }

    if (!found) {
        cout << "\nStudent not found!\n";
    }
}

// Function to count students
void countStudents() {
    cout << "\nTotal Registered Students: " << regQueue.size() << endl;
}

// Main function
int main() {
    int choice;

    do {
        cout << "\n===== Online Examination Registration Queue =====\n";
        cout << "1. Add Student Registration\n";
        cout << "2. Display Queue\n";
        cout << "3. Process Registration\n";
        cout << "4. Search Student\n";
        cout << "5. Count Students\n";
        cout << "6. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;

        switch (choice) {
            case 1: addStudent(); break;
            case 2: displayQueue(); break;
            case 3: processStudent(); break;
            case 4: searchStudent(); break;
            case 5: countStudents(); break;
            case 6: cout << "\nExiting...\n"; break;
            default: cout << "\nInvalid choice!\n";
        }
    } while (choice != 6);

    return 0;
}