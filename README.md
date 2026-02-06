# Tamil
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

int main() {

    int a,b;
    scanf("%d%d",&a,&b);
      printf("Sum: %d\n", a + b);
    printf("Difference: %d\n", a - b);
    printf("Product: %d\n", a * b);
    printf("Quotient: %d\n", a / b);
    printf("Remainder: %d\n", a % b);
    
    return 0;
}



#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

int main() {
    int cost1, qty1, cost2, qty2, cost3, qty3, budget;
    double totalBeforeTax, totalAfterTax;
    scanf("%d %d", &cost1, &qty1);
    scanf("%d %d", &cost2, &qty2);
    scanf("%d %d", &cost3, &qty3);
    scanf("%d", &budget);

    totalBeforeTax = (cost1 * qty1) + (cost2 * qty2) + (cost3 * qty3);

    totalAfterTax = totalBeforeTax + (totalBeforeTax * 0.10);

    printf("Total (Before Tax): %.2lf\n", totalBeforeTax);
    printf("Total (After Tax): %.2lf\n", totalAfterTax);

    if (totalAfterTax <= budget)
        printf("Within Budget");
    else
        printf("Over Budget"); 
 
    return 0;
}






   #include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
int main() {
    int n;
    scanf("%d", &n);
    if (n == 1)
        printf("0");
    else if (n % 2 == 0)
        printf("%d", n / 2);
    else
        printf("%d", n);

    return 0;
}





#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
int main() {
    int n;
    
    scanf("%d", &n);
    
    if (n % 2 == 0)
        printf("true");
    else
        printf("false");
        
    return 0;
}





#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
#include <stdio.h>
int main() {
    int a, b, c;

    scanf("%d", &a);
    scanf("%d", &b);
    scanf("%d", &c);

    if ((a == b && a >= c) || (a == c && a >= b) || (b == c && b >= a)) {
        printf("There is a tie for the greatest number");
    }
 
    else if (a > b && a > c) {
        printf("%d is the greatest", a);
    }
    else if (b > a && b > c) {
        printf("%d is the greatest", b);
    }
    else {
        printf("%d is the greatest", c);
    }

    return 0;
}







#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
#include <stdio.h>

int main() {
    char ch;

    scanf("%c", &ch);
    if (ch >= 'A' && ch <= 'Z')
        printf("Uppercase Alphabet");
    else if (ch >= 'a' && ch <= 'z')
        printf("Lowercase Alphabet");
    else if (ch >= '0' && ch <= '9')
        printf("Digit");
    else
        printf("Special Character");

    return 0;
}





#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
#include <stdio.h>
int main() {
    int a, b, c;
    scanf("%d %d %d", &a, &b, &c);
    if (a + b <= c || b + c <= a || c + a <= b) {
        printf("Not a valid triangle");
    }
    else if (a == b && b == c) {
        printf("Equilateral Triangle");
    }
    else if (a == b || b == c || a == c) {
        printf("Isosceles Triangle");
    }
    else {
        printf("Scalene Triangle");
    }

    return 0;
}




#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
#include <stdio.h>
#include <stdio.h>

int main() {
    int year;
    scanf("%d", &year);
    if ((year % 4 == 0 && year % 100 != 0) || (year % 400 == 0))
        printf("Leap Year");
    else
        printf("Not a Leap Year");

    return 0;
}





#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
#include <stdio.h>
int main() {
    int n, i;
    scanf("%d", &n);
    for (i = 1; i <= n; i++) {
        if (n % i == 0) {
            printf("%d ", i);
        }
    }

    return 0;
}





#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
#include <stdio.h>

int main() {
    int n, i, isPrime = 1;
    scanf("%d", &n);
    if (n <= 1) {
        printf("Not Prime");
        return 0;
    }
    for (i = 2; i <= n / 2; i++) {
        if (n % i == 0) {
            isPrime = 0;
            break;
        }
    }
    if (isPrime == 1)
        printf("Prime");
    else
        printf("Not Prime");

    return 0;
}



#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
#include <stdio.h>

int main() {
    int base, exponent, i;
    int result = 1;
    scanf("%d %d", &base, &exponent);
    for (i = 1; i <= exponent; i++) {
        result = result * base;
    }
    printf("%d", result);

    return 0;
}




#include <stdio.h>

int main()
{
    int n, first, last, temp, digits = 0, p = 1, middle;

    scanf("%d", &n);

    if (n < 10)
    {
        printf("%d", n);
        return 0;
    }

    temp = n;
    while (temp > 9)
    {
        temp = temp / 10;
        p = p * 10;
    }

    first = temp;     
    last = n % 10;    
    middle = (n % p) / 10;

    int result = last * p + middle * 10 + first;

    printf("%d", result);

    return 0;
}




#include <stdio.h>

int main() {
    int n, temp, digits = 0, remainder;
    int sum = 0, power, i;

    scanf("%d", &n);
    temp = n;
    while (temp > 0) {
        digits++;
        temp /= 10;
    }

    temp = n;

    while (temp > 0) {
        remainder = temp % 10;

        power = 1;
        for (i = 0; i < digits; i++) {
            power *= remainder;
        }

        sum += power;
        temp /= 10;
    }
    if (sum == n)
        printf("true");
    else
        printf("false");

    return 0;
}



#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

int main() {

    int rows, columns;
    
    scanf("%d %d", &rows, &columns);
    
    for(int i = 1; i <= rows; i++) {
        for(int j = 1; j <= columns; j++) {
            printf("*");
        }
        printf("\n");
    }
    return 0;
}



#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
#include <stdio.h>

int main() {
    int n, i, j;
    
    scanf("%d", &n);
    for (i = 1; i <= n; i++) {
        for (j = 1; j <= 2 * (n - i); j++) {
            printf(" ");
        }
        for (j = 0; j < (2 * i - 1); j++) {
            printf("%c ", 'A' + j);
        }

        printf("\n");
    }

    return 0;
}




#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
#include <stdio.h>

int main() {
    int n, i, j;

    scanf("%d", &n);

    for (i = 1; i <= n; i++) {

        for (j = 1; j <= n - i; j++)
            printf(" ");

        if (i == 1) {
            printf("*");
        } else {
            printf("*");
            for (j = 1; j <= 2 * i - 3; j++)
                printf(" ");
            printf("*");
        }

        printf("\n");
    }

    for (i = n - 1; i >= 1; i--) {

        for (j = 1; j <= n - i; j++)
            printf(" ");

        if (i == 1) {
            printf("*");
        } else {
            printf("*");
            for (j = 1; j <= 2 * i - 3; j++)
                printf(" ");
            printf("*");
        }

        printf("\n");
    }

    return 0;
}





#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
#include <stdio.h>

int main() {
    int n, i, j;
    scanf("%d", &n);

    int mid = n / 2 + 1;   

    for (i = 1; i <= n; i++) {
        for (j = 1; j <= n; j++) {
            if (i == j || i + j == n + 1 || i == mid || j == mid)
                printf("* ");
            else
                printf("  ");   
        }
        printf("\n");
    }

    return 0;
}




#include <stdio.h>

int main() {
    int n, i, j, start;

    scanf("%d", &n);

    for (i = 0; i < n; i++) {
        if (i % 2 == 0)
            start = 1;
        else
            start = 0;
        for (j = 0; j < n - i; j++) {
            printf("%d", start);
            start = 1 - start;
        }

        printf("\n");
    }

    return 0;
}




#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
#include <stdio.h>

int main() {
    int n, i, j;

    scanf("%d", &n);

    for (i = n; i >= 1; i--) {
        for (j = 1; j <= i; j++) {
            printf("*");
        }
        printf("\n");
    }

    return 0;
}

