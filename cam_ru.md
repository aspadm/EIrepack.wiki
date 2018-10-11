[English version](./cam)

## Формат: CAM

### Описание  
Настройки камеры

### Визуализация

![структура cam, png изображение](./images/cam.png)

### Структура  
Файл не содержит заголовка.  
Всё содержимое файла - структуры по 36 байт:

```c
typedef struct
{
    float x, y, z;
} vec3;

typedef struct
{
    float w, x, y, z;
} quat;

struct cam_record
{
    uint unknown1;
    uint unknown2;
    vec3 position;
    quat rotation; // кватернион
};
```