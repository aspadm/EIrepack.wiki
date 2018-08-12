[English version](./sec)

## Формат: SEC

### Описание  
Сектор карты (участок)

### Структура  
Файл начинается с заголовка:  

```c
struct header
{
    uint magic; // 74 F7 4B CF

    byte water;
};
```

После него располагаются данные:

```c
struct vertex
{
    byte x_offset;
    byte y_offset;
    ushort altitude; // высота по z

    uint packed_normal;
};

struct vertex land_vertex_array[33][33];
```

Если ```water != 0```, то есть дополнительный набор вершин:
```c
struct vertex water_vertex_array[33][33];
```

Далее расположена текстурная информация:

```c
ushort land_textures[16][16];
```

Если ```water != 0```, то есть дополнительный набор текстур:
```c
ushort water_textures[16][16];
```

И в конце файла, если ```water != 0```:

```c
uint water_visible[16][16]; // 1 если тайл воды виден
```

### Дополнительная информация  
Распаковка нормали (10 битов на ось z, по 11 на x и y):  
```c
uint packed_normal;

float x = ((float)((packed_normal >> 11) & 0x7FF) - 1000.0f) / 1000.0f;
float y = ((float)(packed_normal & 0x7FF) - 1000.0f) / 1000.0f;
float z = (float)(packed_normal >> 22) / 1000.0f;
```