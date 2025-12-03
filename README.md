# COUNTSORT
COUNTSORT PROGRAM
#include <stdio.h>

void countingSort(int arr[], int n) {
    int max = arr[0];

    // Find maximum value
    for (int i = 1; i < n; i++) {
        if (arr[i] > max)
            max = arr[i];
    }

    // Create count array
    int count[max + 1];

    // Initialize count array with 0
    for (int i = 0; i <= max; i++)
        count[i] = 0;

    // Count each element
    for (int i = 0; i < n; i++)
        count[arr[i]]++;

    // Build the sorted array
    int index = 0;
    for (int i = 0; i <= max; i++) {
        while (count[i] > 0) {
            arr[index++] = i;
            count[i]--;
        }
    }
}

int main() {
    int arr[] =  {4, 2, 2, 8, 3, 3, 1};
    int n = sizeof(arr) / sizeof(arr[0]);

    countingSort(arr, n);

    printf("Sorted array: ");
    for (int i = 0; i < n; i++)
        printf("%d ", arr[i]);

    return 0;
}
