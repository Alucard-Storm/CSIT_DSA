## Simple Linked List

```cpp
#include <iostream>
using namespace std;

// Node structure
struct Node {
    int data;
    Node* next;
};

// Insert node at the end
void insert(Node* &head, int value) {

    Node* newNode = new Node();

    newNode->data = value;
    newNode->next = NULL;

    if (head == NULL) {
        head = newNode;
    }
    else {
        Node* temp = head;

        while (temp->next != NULL) {
            temp = temp->next;
        }

        temp->next = newNode;
    }
}

// Display linked list
void display(Node* head) {

    Node* temp = head;

    while (temp != NULL) {
        cout << temp->data << " -> ";
        temp = temp->next;
    }

    cout << "NULL";
}

int main() {

    Node* head = NULL;

    insert(head, 10);
    insert(head, 20);
    insert(head, 30);
    insert(head, 40);

    cout << "Linked List: ";
    display(head);

    return 0;
}
```

## Linked List


```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

int main() {

    Node* first = NULL;
    Node* second = NULL;
    Node* third = NULL;

    // Creating nodes
    first = new Node();
    second = new Node();
    third = new Node();

    // Taking user input
    cout << "Enter first number: ";
    cin >> first->data;

    cout << "Enter second number: ";
    cin >> second->data;

    cout << "Enter third number: ";
    cin >> third->data;

    // Connecting nodes
    first->next = second;
    second->next = third;
    third->next = NULL;

    // Display linked list
    Node* temp = first;

    cout << "Linked List: ";

    while (temp != NULL) {
        cout << temp->data << " ";
        temp = temp->next;
    }

    return 0;
}
```

## Node (Structure)

```cpp
struct Node {
    int data;
};

int main() {
    Node* ptr = new Node();

    ptr->data = 10;

    cout << ptr->data;

    return 0;
}
```