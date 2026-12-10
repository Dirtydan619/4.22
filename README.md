#include <iostream>
#include <string>

using namespace std;

int main() {
    // 1. Declare and initialize the four variables
    string name = "Jordan";
    int age = 21;
    double salary = 52500.50;
    bool arkansasResident = true;

    // 2. Make four pointers pointing to those variables
    string* namePtr = &name;
    int* agePtr = &age;
    double* salaryPtr = &salary;
    bool* residentPtr = &arkansasResident;

    // 3. Print out the memory addresses using the pointer variables
    cout << "--- Memory Addresses ---" << endl;
    cout << "Address of name:             " << namePtr << endl;
    cout << "Address of age:              " << agePtr << endl;
    cout << "Address of salary:           " << salaryPtr << endl;
    cout << "Address of arkansasResident: " << residentPtr << endl;

    cout << "\n";

    // 4. Print out the values by dereferencing the pointer variables
    cout << "--- Dereferenced Values ---" << endl;
    cout << "Value of name:               " << *namePtr << endl;
    cout << "Value of age:                " << *agePtr << endl;
    cout << "Value of salary:             " << *salaryPtr << endl;
    cout << "Value of arkansasResident:   " << boolalpha << *residentPtr << endl;

    return 0;
}
