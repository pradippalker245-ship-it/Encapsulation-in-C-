# Encapsulation-in-C-
My c++ language daily practice 
#include <iostream>
using namespace std;

class Student
{
private:
    int marks;

public:
    void setMarks(int m)
    {
        marks = m;
    }

    void getMarks()
    {
        cout << marks;
    }
};

int main()
{
    Student s;

    s.setMarks(90);
    s.getMarks();

    return 0;
}
