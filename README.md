# Project 5 – Library Management System

## Overview
The Library Management System project is developed in C++ using Object-Oriented Programming (OOP) concepts.

GDB : - https://onlinegdb.com/Cyo8Glzqb

This system allows users to manage different library items such as:
- Books
- DVDs
- Magazines

Users can:
- Add library items
- Display item details
- Check out items
- Return items

The project also demonstrates:
- Inheritance
- Polymorphism
- Abstraction
- Exception Handling

---

# Features

## Book Management
- Add books with:
  - Title
  - Author
  - Due Date
  - Number of Pages

## DVD Management
- Add DVDs with:
  - Title
  - Author
  - Due Date
  - Duration

## Magazine Management
- Add magazines with:
  - Title
  - Author
  - Due Date
  - Issue Number

## Additional Functionalities
- Display all library items
- Check out items
- Return items
- Exception handling for invalid input

---

# OOP Concepts Used
- Classes and Objects
- Abstract Class
- Inheritance
- Polymorphism
- Encapsulation
- Function Overriding
- Exception Handling
- Dynamic Memory Allocation

---

# Source Code

```cpp
#include <iostream>
using namespace std;

class LibraryItem {
private:
    string title;
    string author;
    string dueDate;

public:
    LibraryItem(string t, string a, string d) {
        title = t;
        author = a;
        dueDate = d;
    }

    string getTitle() {
        return title;
    }

    string getAuthor() {
        return author;
    }

    string getDueDate() {
        return dueDate;
    }

    void setTitle(string newTitle) {
        title = newTitle;
    }

    void setAuthor(string newAuthor) {
        author = newAuthor;
    }

    void setDueDate(string newDueDate) {
        dueDate = newDueDate;
    }

    virtual void checkOut() = 0;
    virtual void returnItem() = 0;
    virtual void displayDetails() = 0;

    virtual ~LibraryItem() {}
};

class Book : public LibraryItem {
private:
    int pages;

public:
    Book(string t, string a, string d, int p)
        : LibraryItem(t, a, d) {
        if (p < 0) {
            throw invalid_argument("Pages cannot be negative");
        }
        pages = p;
    }

    void checkOut() override {
        cout << "Book Checked Out Successfully\n";
    }

    void returnItem() override {
        cout << "Book Returned Successfully\n";
    }

    void displayDetails() override {
        cout << "\nBook Details\n";
        cout << "Title : " << getTitle() << endl;
        cout << "Author : " << getAuthor() << endl;
        cout << "Due Date : " << getDueDate() << endl;
        cout << "Pages : " << pages << endl;
    }
};

class DVD : public LibraryItem {
private:
    int duration;

public:
    DVD(string t, string a, string d, int dur)
        : LibraryItem(t, a, d) {
        if (dur < 0) {
            throw invalid_argument("Duration cannot be negative");
        }
        duration = dur;
    }

    void checkOut() override {
        cout << "DVD Checked Out Successfully\n";
    }

    void returnItem() override {
        cout << "DVD Returned Successfully\n";
    }

    void displayDetails() override {
        cout << "\nDVD Details\n";
        cout << "Title : " << getTitle() << endl;
        cout << "Author : " << getAuthor() << endl;
        cout << "Due Date : " << getDueDate() << endl;
        cout << "Duration : " << duration << " Minutes\n";
    }
};

class Magazine : public LibraryItem {
private:
    int issueNumber;

public:
    Magazine(string t, string a, string d, int issue)
        : LibraryItem(t, a, d) {
        if (issue < 0) {
            throw invalid_argument("Issue number cannot be negative");
        }
        issueNumber = issue;
    }

    void checkOut() override {
        cout << "Magazine Checked Out Successfully\n";
    }

    void returnItem() override {
        cout << "Magazine Returned Successfully\n";
    }

    void displayDetails() override {
        cout << "\nMagazine Details\n";
        cout << "Title : " << getTitle() << endl;
        cout << "Author : " << getAuthor() << endl;
        cout << "Due Date : " << getDueDate() << endl;
        cout << "Issue Number : " << issueNumber << endl;
    }
};

int main() {
    const int MAX_ITEMS = 10;
    LibraryItem* libraryItems[MAX_ITEMS];
    int count = 0;
    int choice;

    do {
        cout << "\n===== Library Management System =====\n";
        cout << "1. Add Book\n";
        cout << "2. Add DVD\n";
        cout << "3. Add Magazine\n";
        cout << "4. Display All Items\n";
        cout << "5. Check Out Item\n";
        cout << "6. Return Item\n";
        cout << "7. Exit\n";
        cout << "Enter Choice : ";
        cin >> choice;

        try {
            if (choice == 1) {
                string title, author, dueDate;
                int pages;

                cin.ignore();

                cout << "Enter Book Title : ";
                getline(cin, title);

                cout << "Enter Author Name : ";
                getline(cin, author);

                cout << "Enter Due Date : ";
                getline(cin, dueDate);

                cout << "Enter Pages : ";
                cin >> pages;

                libraryItems[count++] = new Book(title, author, dueDate, pages);

                cout << "Book Added Successfully\n";
            }

            else if (choice == 2) {
                string title, author, dueDate;
                int duration;

                cin.ignore();

                cout << "Enter DVD Title : ";
                getline(cin, title);

                cout << "Enter Author Name : ";
                getline(cin, author);

                cout << "Enter Due Date : ";
                getline(cin, dueDate);

                cout << "Enter Duration : ";
                cin >> duration;

                libraryItems[count++] = new DVD(title, author, dueDate, duration);

                cout << "DVD Added Successfully\n";
            }

            else if (choice == 3) {
                string title, author, dueDate;
                int issue;

                cin.ignore();

                cout << "Enter Magazine Title : ";
                getline(cin, title);

                cout << "Enter Author Name : ";
                getline(cin, author);

                cout << "Enter Due Date : ";
                getline(cin, dueDate);

                cout << "Enter Issue Number : ";
                cin >> issue;

                libraryItems[count++] = new Magazine(title, author, dueDate, issue);

                cout << "Magazine Added Successfully\n";
            }

            else if (choice == 4) {
                for (int i = 0; i < count; i++) {
                    libraryItems[i]->displayDetails();
                }
            }

            else if (choice == 5) {
                int index;

                cout << "Enter Item Number : ";
                cin >> index;

                if (index >= 0 && index < count) {
                    libraryItems[index]->checkOut();
                } else {
                    throw out_of_range("Invalid Item Number");
                }
            }

            else if (choice == 6) {
                int index;

                cout << "Enter Item Number : ";
                cin >> index;

                if (index >= 0 && index < count) {
                    libraryItems[index]->returnItem();
                } else {
                    throw out_of_range("Invalid Item Number");
                }
            }

            else if (choice == 7) {
                cout << "Program Ended\n";
            }

            else {
                cout << "Invalid Choice\n";
            }
        }

        catch (exception& e) {
            cout << "Error : " << e.what() << endl;
        }

    } while (choice != 7);

    for (int i = 0; i < count; i++) {
        delete libraryItems[i];
    }

    return 0;
}
```

---

# Sample Output

## Add Book

```text
===== Library Management System =====

1. Add Book
2. Add DVD
3. Add Magazine
4. Display All Items
5. Check Out Item
6. Return Item
7. Exit

Enter Choice : 1

Enter Book Title : C++ Programming
Enter Author Name : Bjarne Stroustrup
Enter Due Date : 10/05/2026
Enter Pages : 500

Book Added Successfully
```

---

## Display Items

```text
Book Details
Title : C++ Programming
Author : Bjarne Stroustrup
Due Date : 10/05/2026
Pages : 500
```

---

## Check Out Item

```text
Enter Item Number : 0

Book Checked Out Successfully
```

---

## Return Item

```text
Enter Item Number : 0

Book Returned Successfully
```

---

# How to Compile and Run

## Compile

```bash
g++ main.cpp -o library
```

## Run

```bash
./library
```

---

# Conclusion
This project demonstrates the implementation of a Library Management System using C++ and Object-Oriented Programming concepts. It provides efficient management of library items with support for abstraction, inheritance, polymorphism, and exception handling.

---

# Author
Project Title: Project 5 – Library Management System  
Language: C++  
Concepts Used: OOP, Inheritance, Polymorphism, Exception Handling
