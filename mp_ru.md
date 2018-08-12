[English version](./mp)

## Формат: MP

### Описание  
Заголовочный файл уровня

### Структура  
Файл начинается с заголовка:  

```c
struct header
{
    uint magic; // 72 F6 4A CE

    float max_altitude;
    uint x_chunks_count;
    uint y_chunks_count;
    
    uint textures_count;
    uint texture_size;

    uint tiles_count;
    uint tile_size;

    uint objects_count;
    uint animated_tiles_count;
};
```

После него находится ```struct object object_array[header.objects_count];```:  

```c
enum terrain_type
{
    TOT_UNDEF,              // Не задано
    TOT_TERRAIN,            // Базовый ландшафт
    TOT_WATER_NOTEXTURE,    // Вода без текстуры
    TOT_WATER,              // Текстурированная вода
    TOT_GRASS               // Текстурированная трава
};

struct object
{
    uint type; // используются значения из enum terrain_type
    
    float r, g, b; // цвет
    float opacity;
    float self_illumination;

    float wave_multiplier;
    float warp_speed;

    uint reserved[3];
};
```

Затем ```uint id_array[tiles_count];``` - звук шагов?

В самом конце - ```struct animated animated_tiles[animated_tiles_count];```:

```c
struct animated
{
    ushort animated_tile_index;
    ushort animation_phases;
};
```