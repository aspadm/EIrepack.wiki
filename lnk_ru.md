[English version](./lnk)

## Формат: LNK

### Описание  
Иерархия костей модели

### Структура  
```c
typedef struct
{
    uint len_name;
    char name[len_name];
    
    uint len_parent_name;
    char parent_name[len_parent_name];
} bone;

uint bones_count;
bone bones[bones_count];
```

Имя родителя основной кости - пустая строка (длины 0).  
Кости перечислены в безопасном для последовательного чтения порядке - родитель всегда объявлен до потомка.