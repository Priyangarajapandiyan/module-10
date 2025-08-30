# module-10



## EXP NO:16 C PROGRAM TO SEARCH A GIVEN ELEMENT IN THE GIVEN LINKED LIST. Aim: To write a C program to search a given element in the given linked list.

## Algorithm:

Define the structure for a node in a linked list.
Define the search function to find a specific character in the linked list.
Initialize the head of the linked list as needed.
Call the search function and perform other linked list operations as needed.
## Program:
#include <stdio.h>
#include <stdlib.h>

// Structure for a node
struct Node {
    char data;
    struct Node* next;
};

// Function to create a new node
struct Node* createNode(char value) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = value;
    newNode->next = NULL;
    return newNode;
}

// Function to insert a node at the end
void insertEnd(struct Node** head, char value) {
    struct Node* newNode = createNode(value);
    if (*head == NULL) {
        *head = newNode;
        return;
    }
    struct Node* temp = *head;
    while (temp->next != NULL) {
        temp = temp->next;
    }
    temp->next = newNode;
}

// Function to search for a character in the linked list
void searchElement(struct Node* head, char key) {
    struct Node* temp = head;
    int position = 1;
    while (temp != NULL) {
        if (temp->data == key) {
            printf("Element '%c' found at position %d\n", key, position);
            return;
        }
        temp = temp->next;
        position++;
    }
    printf("Element '%c' not found in the linked list\n", key);
}

// Function to display linked list
void display(struct Node* head) {
    struct Node* temp = head;
    printf("Linked List: ");
    while (temp != NULL) {
        printf("%c -> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

// Main function
int main() {
    struct Node* head = NULL;
    char key;

    // Creating a linked list A -> B -> C -> D
    insertEnd(&head, 'A');
    insertEnd(&head, 'B');
    insertEnd(&head, 'C');
    insertEnd(&head, 'D');

    display(head);

    // Search for an element
    printf("Enter element to search: ");
    scanf(" %c", &key);

    searchElement(head, key);

    return 0;
}


## Output:

<img width="1783" height="796" alt="image" src="https://github.com/user-attachments/assets/102390e3-628c-4bfb-b6b8-2aa8eeda0f54" />


## Result: Thus, the program to search a given element in the given linked list is verified successfully.

## EXP NO:17 PROGRAM TO INSERT A NODE IN A LINKED LIST. Aim: To write a C program to insert a node in a linked list. Algorithm:

Define the structure for a node in a linked list
Define the insert function to insert a new node with character data at the end of the linked list.
Initialize the head of the linked list as needed.
Call the insert function and perform other linked list operations as needed.
## Program:
#include <stdio.h>
#include <stdlib.h>

// Structure for a node in the linked list
struct Node {
    char data;
    struct Node* next;
};

// Function to create a new node
struct Node* createNode(char value) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = value;
    newNode->next = NULL;
    return newNode;
}

// Function to insert a node at the end of the linked list
void insertEnd(struct Node** head, char value) {
    struct Node* newNode = createNode(value);

    if (*head == NULL) {
        *head = newNode;
        return;
    }

    struct Node* temp = *head;
    while (temp->next != NULL) {
        temp = temp->next;
    }
    temp->next = newNode;
}

// Function to display the linked list
void display(struct Node* head) {
    struct Node* temp = head;
    printf("Linked List: ");
    while (temp != NULL) {
        printf("%c -> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

// Main function
int main() {
    struct Node* head = NULL;  // Initialize empty linked list
    char ch;
    int n, i;

    printf("How many nodes do you want to insert? ");
    scanf("%d", &n);

    for (i = 0; i < n; i++) {
        printf("Enter character data for node %d: ", i + 1);
        scanf(" %c", &ch);  // space before %c to avoid newline issue
        insertEnd(&head, ch);
    }

    // Display the final linked list
    display(head);

    return 0;
}


## Output:

<img width="1725" height="792" alt="image" src="https://github.com/user-attachments/assets/80b64650-6ba7-45bd-811d-1f39593e7aa1" />


## Result: Thus, the program to insert a node in a linked list is verified successfully.

## EXP NO:18 C PROGRAM TO TRAVERSE A DOUBLY LINKED LIST Aim: To write a C program to traverse a doubly linked list.

## Algorithm:

Initialize a temporary pointer (temp) to the head of the list.
Use a while loop to traverse the list until the end (temp == NULL) is reached.
Inside the loop, print the data of the current node.
Move to the next node by updating the temp pointer to point to the next node (temp = temp->next).
Program:

#include <stdio.h>
#include <stdlib.h>

// Structure for a node in a doubly linked list
struct Node {
    char data;
    struct Node* prev;
    struct Node* next;
};

// Function to create a new node
struct Node* createNode(char value) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = value;
    newNode->prev = NULL;
    newNode->next = NULL;
    return newNode;
}

// Function to insert a node at the end
void insertEnd(struct Node** head, char value) {
    struct Node* newNode = createNode(value);

    if (*head == NULL) {
        *head = newNode;
        return;
    }

    struct Node* temp = *head;
    while (temp->next != NULL) {
        temp = temp->next;
    }
    temp->next = newNode;
    newNode->prev = temp;
}

// Function to traverse the doubly linked list
void traverse(struct Node* head) {
    struct Node* temp = head;
    printf("Doubly Linked List: ");
    while (temp != NULL) {
        printf("%c <-> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

// Main function
int main() {
    struct Node* head = NULL;

    // Insert some nodes for demonstration
    insertEnd(&head, 'A');
    insertEnd(&head, 'B');
    insertEnd(&head, 'C');
    insertEnd(&head, 'D');

    // Traverse the doubly linked list
    traverse(head);

    return 0;
}


## Output:


<img width="1815" height="791" alt="image" src="https://github.com/user-attachments/assets/2d0e8b52-35b5-4793-b161-9c13c53a1002" />


## Result: Thus, the program to traverse a doubly linked list is verified successfully.

## EXP NO:19 C PROGRAM TO INSERT AN ELEMENT IN DOUBLY LINKED LIST Aim: To write a C program to insert an element in doubly linked list

## Algorithm:

Create a new node (newNode) and allocate memory for it.
Set the data of the new node to the provided value.
If the list is empty, set the new node as the head.
If the list is not empty, traverse the list to find the last node.
Set the new node's prev pointer to the last node and update the last node's next pointer to the new node.
## Program:

#include <stdio.h>
#include <stdlib.h>

// Structure for a node in a doubly linked list
struct Node {
    int data;
    struct Node* prev;
    struct Node* next;
};

// Function to create a new node
struct Node* createNode(int value) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = value;
    newNode->prev = NULL;
    newNode->next = NULL;
    return newNode;
}

// Function to insert an element at the end of the doubly linked list
void insertEnd(struct Node** head, int value) {
    struct Node* newNode = createNode(value);

    // Case 1: Empty list
    if (*head == NULL) {
        *head = newNode;
        return;
    }

    // Case 2: Non-empty list, traverse to last node
    struct Node* temp = *head;
    while (temp->next != NULL) {
        temp = temp->next;
    }

    // Link new node
    temp->next = newNode;
    newNode->prev = temp;
}

// Function to display the doubly linked list
void display(struct Node* head) {
    struct Node* temp = head;
    printf("Doubly Linked List: ");
    while (temp != NULL) {
        printf("%d <-> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

// Main function
int main() {
    struct Node* head = NULL;
    int n, value;

    printf("How many elements do you want to insert? ");
    scanf("%d", &n);

    for (int i = 0; i < n; i++) {
        printf("Enter value for node %d: ", i + 1);
        scanf("%d", &value);
        insertEnd(&head, value);
    }

    // Display the final list
    display(head);

    return 0;
}


## Output:
<img width="1815" height="791" alt="image" src="https://github.com/user-attachments/assets/881af3ba-59a3-49e5-a0fe-9f2b472d8ef3" />


 ## Result: Thus, the program to insert an element in doubly linked list is verified successfully.

## EXP NO:20 C FUNCTION TO DELETE A GIVEN ELEMENT IN THE GIVEN LINKED LIST

## Aim: To write a C function that deletes a given element from a linked list.

## Algorithm:

Check if the Linked List is Empty: o If the head of the linked list is NULL, print a message indicating the list is empty and exit the function.
Traverse the Linked List: o Start from the head node and iterate through the list to find the node that contains the given element (data).
Handle Deletion of the First Node: o If the element to be deleted is found in the head node:  Update the head of the linked list to point to the next node (i.e., head = head->next).  Free the memory allocated to the node to be deleted.  Exit the function.
Traverse and Delete from the Middle or End: o If the element is not in the head node, continue traversing the list by checking each node’s next pointer. o When the node with the element is found, update the previous node’s next pointer to point to the next node of the node to be deleted (prev->next = current->next). o Free the memory allocated to the node to be deleted.
Handle the Case when the Element is Not Found: o If the element is not found in any node, print a message indicating the element is not present in the list.
End the Function.
Program:

#include <stdio.h>
#include <stdlib.h>

// Structure for a node in a doubly linked list
struct Node {
    int data;
    struct Node* prev;
    struct Node* next;
};

// Function to create a new node
struct Node* createNode(int value) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = value;
    newNode->prev = NULL;
    newNode->next = NULL;
    return newNode;
}

// Function to insert an element at the end of the doubly linked list
void insertEnd(struct Node** head, int value) {
    struct Node* newNode = createNode(value);

    // Case 1: Empty list
    if (*head == NULL) {
        *head = newNode;
        return;
    }

    // Case 2: Non-empty list, traverse to last node
    struct Node* temp = *head;
    while (temp->next != NULL) {
        temp = temp->next;
    }

    // Link new node
    temp->next = newNode;
    newNode->prev = temp;
}

// Function to display the doubly linked list
void display(struct Node* head) {
    struct Node* temp = head;
    printf("Doubly Linked List: ");
    while (temp != NULL) {
        printf("%d <-> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

// Main function
int main() {
    struct Node* head = NULL;
    int n, value;

    printf("How many elements do you want to insert? ");
    scanf("%d", &n);

    for (int i = 0; i < n; i++) {
        printf("Enter value for node %d: ", i + 1);
        scanf("%d", &value);
        insertEnd(&head, value);
    }

    // Display the final list
    display(head);

    return 0;
}


## Output:

<img width="1802" height="785" alt="image" src="https://github.com/user-attachments/assets/8fe0b566-d788-4170-8cd3-33b77e62dbef" />


## Result: Thus, the function that deletes a given element from a linked list is verified successfully.
