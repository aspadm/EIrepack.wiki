[На русском](./cam_ru)

## Format: CAM

### Description  
Cameras settings

### Visualization

![cam structure svg image](./images/cam.svg)

### Structure  
File don't contain header.  
All file is 36 bytes records:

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
    quat rotation; // quaternion
};
```