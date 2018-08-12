[На русском](./sec_ru)

## Format: SEC

### Description  
Map chunk (section)

### Structure  
File contain one header:  

```c
struct header
{
    uint magic; // 74 F7 4B CF

    byte water;
};
```

After header lay data arrays:

```c
struct vertex
{
    byte x_offset;
    byte y_offset;
    ushort altitude; // z coord

    uint packed_normal;
};

struct vertex land_vertex_array[33][33];
```

If ```water != 0``` there are additional vertex table:
```c
struct vertex water_vertex_array[33][33];
```

After that lay texture information:

```c
ushort land_textures[16][16];
```

If ```water != 0``` there are additional textures table:
```c
ushort water_textures[16][16];
```

After that if ```water != 0```:

```c
uint water_visible[16][16]; // 1 if visible
```