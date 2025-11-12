#include <stdio.h>
#include <string.h>

struct Student {
    int roll;
    char name[50];
    float marks;
};

int main() {
    struct Student s[100];
    int n, i, choice, roll, found = 0;

    printf("Enter number of students: ");
    scanf("%d", &n);

    // Create
    for (i = 0; i < n; i++) {
        printf("\nEnter details of student %d\n", i + 1);
        printf("Roll No: ");
        scanf("%d", &s[i].roll);
        printf("Name: ");
        scanf("%s", s[i].name);
        printf("Marks: ");
        scanf("%f", &s[i].marks);
    }

    do {
        printf("\n1. Display\n2. Search\n3. Exit\nEnter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
        case 1:
            printf("\nRoll\tName\tMarks\n");
            for (i = 0; i < n; i++)
                printf("%d\t%s\t%.2f\n", s[i].roll, s[i].name, s[i].marks);
            break;

        case 2:
            printf("Enter roll number to search: ");
            scanf("%d", &roll);
            found = 0;
            for (i = 0; i < n; i++) {
                if (s[i].roll == roll) {
                    printf("Record found: %d\t%s\t%.2f\n", s[i].roll, s[i].name, s[i].marks);
                    found = 1;
                    break;
                }
            }
            if (!found)
                printf("Record not found!\n");
            break;

        case 3:
            printf("Exiting...\n");
            break;

        default:
            printf("Invalid choice!\n");
        }
    } while (choice != 3);

    return 0;
}
