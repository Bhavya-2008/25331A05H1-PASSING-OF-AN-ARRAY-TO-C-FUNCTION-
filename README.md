# 25331A05H1-PASSING-OF-AN-ARRAY-TO-C-FUNCTION-
  #include <stdio.h>
// Function declaration
void displayArray(int arr[], int size);
int main() 
{
    int numbers[5] = {10, 20, 30, 40, 50};
    // Passing array to function
    displayArray(numbers, 5);
    return 0;
}
// Function definition
void displayArray(int arr[], int size) {
    int i;
    printf("Array elements are:\n");
    for (i = 0; i < size; i++) 
{
        printf("%d ", arr[i]);
    }
    printf("\n");
}
