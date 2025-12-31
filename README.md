# product_catalog
#include <stdio.h>p
#include <stdlib.h>
#include <string.h>
struct Product {
int id;
char name[30];
char description[50];
float price;
};
int main() {
int n, choice;
struct Product *p;
printf("Enter number of products: ");
scanf("%d", &n);
p = calloc(n, sizeof(struct Product));
if (!p) return 1;
for (int i = 0; i < n; i++) {
printf("\nProduct %d ID: ", i+1); scanf("%d", &p[i].id);
printf("Name: "); scanf("%s", p[i].name);
printf("Description: "); scanf("%s", p[i].description);
printf("Price: "); scanf("%f", &p[i].price);
}
do {
printf("\n1.View 2.Sort Name 3.Sort Price 4.Exit\nChoice: ");
scanf("%d", &choice);
if (choice == 1) {
printf("\nID\tName\t\tPrice\tDescription\n");
for (int i = 0; i < n; i++)
printf("%d\t%-15s %.2f\t%s\n", p[i].id, p[i].name, p[i].price,p[i].description);
}
else if (choice == 2) {
for (int i = 0; i < n-1; i++)
for (int j = 0; j < n-i-1; j++)
if (strcmp(p[j].name, p[j+1].name) > 0) {
struct Product tmp = p[j]; p[j] = p[j+1]; p[j+1] = tmp;
}
Product
catalog
}
else if (choice == 3) {
for (int i = 0; i < n-1; i++)
for (int j = 0; j < n-i-1; j++)
if (p[j].price > p[j+1].price) {
struct Product tmp = p[j]; p[j] = p[j+1]; p[j+1] = tmp;
}
}
} while (choice != 4);
free(p);
return 0;
}
