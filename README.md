# printer-queue-using-DLL
#c++ #DSA #DLL a queue take name, document detail and ask user the type of print and make a first in first out order
#include <iostream>
#include <string>
using namespace std;
class node
{
public:
    string name;
    string d_name;
    int pages;
    string print_type;
    node *next;
    node *prev;
    node(string n, string dn, int p, string pty)
    {
        name = n;
        d_name = dn;
        pages = p;
        print_type = pty;
        next = prev = NULL;
    }
};
class queue
{
public:
    node *rare;
    node *front;
    int currsize;
    queue()
    {
        rare = front = NULL;
        currsize = 0;
    }
    bool isempty()
    {
        if (rare == NULL)
        {
            return true;
        }
        else
        {
            return false;
        }
    }
    void enqueue(string n, string dn, int p, string pty)
    {
        node *newbox = new node(n, dn, p, pty);
        if (isempty())
        {
            cout << "queue was empty now adding first element" << endl;
            rare = front = newbox;
            cout << "1st insertion succsefull" << " " << rare->name << endl;
        }
        else
        {
            rare->next = newbox;
            newbox->next = NULL;
            newbox->prev = rare;
            rare = newbox;
            cout << "inserted data is" << " " << rare->name << " " << rare->d_name << endl;
        }
        currsize++;
    }
   void dequeue()
{
    if (isempty())
    {
        cout << "underflow !! queue is empty" << endl;
        return;
    }

    node *temp = front;

    cout << "deleted data is " << temp->name << " " << temp->d_name << endl;

    front = front->next;

    if (front != NULL)
        front->prev = NULL;
    else
        rare = NULL; // queue is empty now

    delete temp;
    currsize--;
}

    void getfront()
    {
        if (isempty())
        {
            cout << "queue is empty" << endl;
            return;
        }
        cout << "elements on front is" << " " << front->name << " " << front->d_name << " " << front->pages << " " << front->print_type << endl;
    }
    int getsize()
    {
        return currsize;
    }
    void display()
    {
        node *temp = front;
        cout << "data in queue is" << endl;
        while (temp != NULL)
        {
            
            cout << temp->name << " ";
            cout << temp->d_name << " ";
            cout << temp->pages << " ";
            cout << temp->print_type << " ";
            temp = temp->next;
        }
        cout << endl;
    }
};
int main()
{
    queue q;
    int choice;
    string n, dn, pty;
    int p;
    do
    {
        cout << "1.enqueue \n2.dequeue\n3.get front\n4.getsize\n5.display" << endl;
        cout << "enter your choice" << endl;
        cin >> choice;
        if (choice == 1)
        {
            cout << "enter user name" << endl;
            cin >> n;
            cout << "enter document name" << endl;
            cin >> dn;
            cout << "enter number of pages" << endl;
            cin >> p;
            cin.ignore();
            cout << "enter print type(colour print or white black)" << endl;
            getline(cin, pty);
            q.enqueue(n, dn, p, pty);
        }
        else if (choice == 2)
        {
            q.dequeue();
        }
        else if (choice == 3)
        {
            q.getfront();
        }
        else if (choice == 4)
        {
           cout<<"current size is"<< q.getsize()<<endl;
        }
        else if (choice == 5)
        {
            q.display();
        }
        else
        {
            cout << "invalid input" << endl;
        }
    } while (choice != 6);
}