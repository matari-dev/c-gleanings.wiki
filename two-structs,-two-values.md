I thought that `s2 = s1` would have s2 pointing at the same `student struct` as s1 but when I changed the age for s1 to 72, the age for s2 stayed the same.  
So it seems s2 is a new and separate instance from s1.

Below is the sample code I used to test that idea.

```c
#include <stdio.h>

struct student {
    int age;
    int grade;
    char name[40];
};

int main() {
    struct student s1 = {19, 9, "Jason"};
    struct student s2;
    
    printf("Assigning, s2 = s1\n");
    s2 = s1;
    
    printf("s1 member vals: %s %d %d\n", s1.name, s1.age, s1.grade);
    printf("s2 member vals: %s %d %d\n\n", s2.name, s2.age, s2.grade);
    
    s1.age = 72;
    printf("Changed s1 age to 72\n\n");
    
    printf("s1 member vals: %s %d %d\n", s1.name, s1.age, s1.grade);
    printf("s2 member vals: %s %d %d\n", s2.name, s2.age, s2.grade);
    
    return 0;
}
```