
#include <iostream>
#include <fstream>
#include <vector>
#include <string>
#include <iomanip>
using namespace std;

// Structure for storing book details
struct Book {
    int id;
    string title;
    string author;
    bool issued;
};

vector<Book> books;

// Save books in a file
void saveBooks() {
    ofstream file("books.txt");

    for (const auto &b : books) {
        file << b.id << "|"
             << b.title << "|"
             << b.author << "|"
             << b.issued << "\n";
    }

    file.close();
}

// Load books from file
void loadBooks() {
    ifstream file("books.txt");

    if (!file) {
        return;
    }

    Book b;
    char separator;

    while (file >> b.id >> separator &&
           getline(file, b.title, '|') &&
           getline(file, b.author, '|') &&
           file >> b.issued) {

        books.push_back(b);
    }

    file.close();
}

// Check if book ID already exists
bool idExists(int id) {
    for (const auto &b : books) {
        if (b.id == id) {
            return true;
        }
    }

    return false;
}

// Add a new book
void addBook() {
    Book b;

    cout << "\nEnter Book ID: ";
    cin >> b.id;

    if (idExists(b.id)) {
        cout << "Book ID already exists!\n";
        return;
    }

    cin.ignore();

    cout << "Enter Book Title: ";
    getline(cin, b.title);

    cout << "Enter Author Name: ";
    getline(cin, b.author);

    b.issued = false;

    books.push_back(b);

    saveBooks();

    cout << "\nBook added successfully!\n";
}

// Display all books
void displayBooks() {
    if (books.empty()) {
        cout << "\nNo books available.\n";
        return;
    }

    cout << "\n========== LIBRARY BOOKS ==========\n";

    cout << left
         << setw(10) << "ID"
         << setw(25) << "TITLE"
         << setw(20) << "AUTHOR"
         << "STATUS\n";

    cout << "-------------------------------------------------------------\n";

    for (const auto &b : books) {
        cout << left
             << setw(10) << b.id
             << setw(25) << b.title
             << setw(20) << b.author
             << (b.issued ? "Issued" : "Available")
             << "\n";
    }
}

// Search for a book
void searchBook() {
    string name;
    bool found = false;

    cin.ignore();

    cout << "\nEnter book title: ";
    getline(cin, name);

    for (const auto &b : books) {
        if (b.title == name) {
            cout << "\nBook Found!\n";
            cout << "ID: " << b.id << "\n";
            cout << "Title: " << b.title << "\n";
            cout << "Author: " << b.author << "\n";
            cout << "Status: "
                 << (b.issued ? "Issued" : "Available")
                 << "\n";

            found = true;
        }
    }

    if (!found) {
        cout << "Book not found!\n";
    }
}

// Issue a book
void issueBook() {
    int id;

    cout << "\nEnter Book ID to issue: ";
    cin >> id;

    for (auto &b : books) {
        if (b.id == id) {

            if (b.issued) {
                cout << "This book is already issued!\n";
            }
            else {
                b.issued = true;
                saveBooks();

                cout << "Book issued successfully!\n";
            }

            return;
        }
    }

    cout << "Book ID not found!\n";
}

// Return a book
void returnBook() {
    int id;

    cout << "\nEnter Book ID to return: ";
    cin >> id;

    for (auto &b : books) {
        if (b.id == id) {

            if (!b.issued) {
                cout << "This book is already available!\n";
            }
            else {
                b.issued = false;
                saveBooks();

                cout << "Book returned successfully!\n";
            }

            return;
        }
    }

    cout << "Book ID not found!\n";
}

// Display available books
void availableBooks() {
    bool found = false;

    cout << "\n========== AVAILABLE BOOKS ==========\n";

    for (const auto &b : books) {
        if (!b.issued) {
            cout << "ID: " << b.id
                 << " | Title: " << b.title
                 << " | Author: " << b.author << "\n";

            found = true;
        }
    }

    if (!found) {
        cout << "No available books.\n";
    }
}

// Main function
int main() {

    loadBooks();

    int choice;

    do {
        cout << "\n====================================\n";
        cout << "      SMART LIBRARY MANAGEMENT\n";
        cout << "====================================\n";

        cout << "1. Add Book\n";
        cout << "2. Display All Books\n";
        cout << "3. Search Book\n";
        cout << "4. Issue Book\n";
        cout << "5. Return Book\n";
        cout << "6. Available Books\n";
        cout << "7. Exit\n";

        cout << "\nEnter your choice: ";
        cin >> choice;

        switch (choice) {

            case 1:
                addBook();
                break;

            case 2:
                displayBooks();
                break;

            case 3:
                searchBook();
                break;

            case 4:
                issueBook();
                break;

            case 5:
                returnBook();
                break;

            case 6:
                availableBooks();
                break;

            case 7:
                saveBooks();
                cout << "\nThank you for using Smart Library!\n";
                break;

            default:
                cout << "\nInvalid choice. Try again!\n";
        }

    } while (choice != 7);

    return 0;
}
