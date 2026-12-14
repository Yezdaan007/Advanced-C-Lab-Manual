# EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

## Aim:
To write a C program to display stack elements using an array.
Algorithm:
1.	Include Necessary Header Files
2.	Declare Global Variables
3.	Define the Display Function
4.	Main Function (or Other Relevant Code)
5.	Initialize the stack and top as needed.
6.	Perform stack operations (push, pop, etc.).
7.	Use the display function to visualize the stack's contents
 
## Program:

```
#include <stdio.h>

int main()
{
    int stack[100], n, i;

    scanf("%d", &n);

    for(i = 0; i < n; i++)
    {
        scanf("%d", &stack[i]);
    }

    printf("Stack elements are:\n");

    for(i = n - 1; i >= 0; i--)
    {
        printf("%d\n", stack[i]);
    }

    return 0;
}
```

## Output:


![alt text](image-12.png)


## Result:
Thus, the program to display stack elements using an array is verified successfully.
 

# EXP NO:12  PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY.
## Aim:
To create a C program to push the given element in to a stack using array.
Algorithm:
1.	Declare global variables for the stack size, top index, and the stack itself.
2.	Define the push function to add a floating-point number to the stack.
3.	Initialize the stack size, top index, and the stack itself.
4.	Call the push function as needed.
 
## Program:


```
#include <stdio.h>

int main()
{
    int stack[100], n, i, value;

    scanf("%d", &n);

    for(i = 0; i < n; i++)
    {
        scanf("%d", &stack[i]);
    }

    scanf("%d", &value);

    if(n >= 100)
    {
        printf("Stack Overflow");
    }
    else
    {
        stack[n] = value;
        n++;

        printf("Stack elements are:\n");

        for(i = n - 1; i >= 0; i--)
        {
            printf("%d\n", stack[i]);
        }
    }

    return 0;
}
```


## Output:


![alt text](image-13.png)


## Result:
Thus, the program to push the given element in to a stack using array is verified successfully


 
# EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.
## Aim:
To write a C program to display queue elements using array

## Algorithm:
1.	Declare global variables for the queue, rear, front, and iteration.
2.	Define the display function to print the elements of the queue.
3.	Initialize the queue, rear, and front as needed.
4.	Call the display function and perform other queue operations as needed.
 
## Program:

```
#include <stdio.h>

int main()
{
    int queue[100], n, i;

    scanf("%d", &n);

    for(i = 0; i < n; i++)
    {
        scanf("%d", &queue[i]);
    }

    printf("Queue elements are:\n");

    for(i = 0; i < n; i++)
    {
        printf("%d ", queue[i]);
    }

    return 0;
}
```

## Output:


![alt text](image-14.png)


## Result:
Thus, the program to display queue elements using array is verified successfully.


 
# EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY.
## Aim:
To write a C program to insert elements in queue using array.

## Algorithm:
1.	Declare global variables for the size, rear, front, and the queue itself.
2.	Define the enqueue function to add a float to the queue.
3.	Initialize the rear, front, and size of the queue as needed.
4.	Call the enqueue function as needed.

## Program:

```

#include <stdio.h>

int main()
{
    int queue[100], n, i, value;

    scanf("%d", &n);

    for(i = 0; i < n; i++)
    {
        scanf("%d", &queue[i]);
    }

    scanf("%d", &value);

    if(n >= 100)
    {
        printf("Queue is Full");
    }
    else
    {
        queue[n] = value;
        n++;

        printf("Queue elements are:\n");

        for(i = 0; i < n; i++)
        {
            printf("%d ", queue[i]);
        }
    }

    return 0;
}

```

## Output:


![alt text](image-15.png)


## Result:
Thus, the program to insert elements in queue using array is verified successfully.



# EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY

## Aim:

To create a function in C that deletes an element from a queue implemented using an array.

## Algorithm:

1.	Check if the Queue is Empty
o	If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.
2.	Delete the Front Element
o	If the queue is not empty, the element at the front index is deleted.
o	Increment the front pointer by 1 to remove the element and point to the next element in the queue.
3.	Check if the Queue Becomes Empty After Deletion:
o	After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.
4.	End the Function.



## Program:

```
#include <stdio.h>

int main()
{
    int queue[100], n, i;

    scanf("%d", &n);

    for(i = 0; i < n; i++)
    {
        scanf("%d", &queue[i]);
    }

    if(n == 0)
    {
        printf("Queue is Empty");
    }
    else
    {
        printf("Deleted element: %d\n", queue[0]);

        for(i = 0; i < n - 1; i++)
        {
            queue[i] = queue[i + 1];
        }

        n--;

        printf("Queue elements are:\n");

        for(i = 0; i < n; i++)
        {
            printf("%d ", queue[i]);
        }
    }

    return 0;
}

```

## Output:


![alt text](image-16.png)


## Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
