#include <iostream>
using namespace std;

int main() {
    int a = 5;
    int* ptr = &a;   // initialize pointer properly

    cout << "Value of a: " << *ptr << endl;

    // Removed invalid assignment (&a = ptr)
    // Instead, demonstrate pointer usage safely
    cout << "Address of a: " << ptr << endl;

    cout << "Program finished!" << endl;
    return 0;
}
