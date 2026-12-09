# cpp
#include <iostream>
#include <cmath>
#include <algorithm>

using namespace std;

bool isPrime(int num);
void printPrimesInRange(int n, int m);

int main()
{
    int choice;
    do
    {
        cout << "=== Practical Work 10 (Task 17) ===" << endl;
        cout << "1 - Check if a number is prime" << endl;
        cout << "2 - Print all prime numbers in range [n, m]" << endl;
        cout << "0 - Exit" << endl;
        cout << "Your choice: ";
        cin >> choice;

        if (choice == 1)
        {
            int k;
            cout << "Enter a natural number: ";
            cin >> k;
            if (isPrime(k))
            {
                cout << "Number " << k << " is PRIME" << endl;
            }
            else
            {
                cout << "Number " << k << " is NOT prime" << endl;
            }
            cout << endl;
        }
        else if (choice == 2)
        {
            int n, m;
            cout << "Enter start of range n: ";
            cin >> n;
            cout << "Enter end of range m: ";
            cin >> m;
            printPrimesInRange(n, m);
            cout << endl;
        }
        else if (choice != 0)
        {
            cout << "Invalid menu option!" << endl << endl;
        }
    } while (choice != 0);

    return 0;
}

bool isPrime(int num)
// Функція перевірки числа на простоту
{
    if (num <= 1)
    {
        return false;
    }
    if (num == 2)
    {
        return true;
    }
    if (num % 2 == 0)
    {
        return false;
    }
    int limit = static_cast<int>(sqrt(static_cast<double>(num)));
    for (int i = 3; i <= limit; i += 2)
    {
        if (num % i == 0)
        {
            return false;
        }
    }
    return true;
}

void printPrimesInRange(int n, int m)
// Функція виведення всіх простих чисел на проміжку [n, m]
{
    int start = min(n, m);
    int end = max(n, m);
    bool found = false;

    cout << "Prime numbers in [" << start << ", " << end << "]: ";
    for (int i = start; i <= end; i++)
    {
        if (isPrime(i))
        {
            cout << i << " ";
            found = true;
        }
    }
    if (!found)
    {
        cout << "
No prime numbers found in [" << start << ", " << end << "]";
    }
    cout << endl;
}
