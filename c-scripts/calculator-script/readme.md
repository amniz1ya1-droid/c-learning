Это мой первый полноценный скрипт на `C`. Обычный калькулятор

Ну а что? Все с чего то начинают ;p

```C
#include <stdio.h> 
#include <string.h>

// загружаю библиотеки которые мне понадобятся

int main() { // создаю главную функцию

    int z, x;
    char c, v;

    // создаю четыре переменные

    while (1) { // начинаю бесконечный цикл
        printf("\n[===] Start... [===]\n\n"); // приветствие 

        printf("[+] Input first number: ");
        scanf("%d", &z);

        // Беру первое число которое ввёл пользователь и засовываю его в переменную z

        printf("[+] Input second number: ");
        scanf("%d", &x);

        // делаю такой же процесс со вторым числом
      
        printf("[+] Pick: \n\n+ (plus)\n- (minus)\n* (unmozhit) \n/ (delut)\n\n");
        scanf(" %c", &c);

        // проверяем, какое действие выбрал пользователь

        if (c == '+') {
            printf("[=] Result: %d\n\n", z+x);
        } else if (c == '-') {
            printf("[=] Result: %d\n\n", z-x);
        } else if (c == '*') {
            printf("[=] Result: %d\n\n", z*x);
        } else if (c == '/') {
            printf("[=] Result: %d\n\n", z/x);
        } else {
            printf("[!] Invalid operator\n");
        }

        // в зависимости от выбранного оператора печатаем нужный пользователю результат

        printf("[?] Wanna end? (y/n) ");
        scanf(" %c", &v);

        // спрашиваем, хочет ли пользователь закончить цикл

        if (v == 'y') {
            break;
        } else if (v == 'n') {
            // hallo, lol
        } else {
            printf("[!] Invalid operator. Breaking cycle...\n\n");
            break;
        }
    }

    return 0;
}
```
