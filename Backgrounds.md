DBS files inside the DATA folder are used to store backgrounds and masking graphics + data. These files are arranged like Dino Crisis packages, but can hold multiple containers instead of just a series of packed entries. They store in the following manner:
```
|-Package
|--Masking data
|--JPEG background
|--Mask palette (optional)
|--Mask graphics (optional)
|-Package
|-[...]
|-Package
```
## Masking data
The masking data is stored with 4 leading bytes counting how many mask entries there are in the structure, and the following structure to dictate how masks are assembled on screen:
```cpp
typedef struct mask_t
{
    uint8_t x;           // screen position: x / 16
    uint8_t y: 4;        // screen position: y / 16
    uint8_t dummy : 4;   // unused
    uint16_t depth;      // z-depth value
} mask_s;
```
Each entry represents a 16x16 square in the masking graphics, with no uv maps required.

The whole structure can be represented like this:
```cpp
typedef struct maskdata_t
{
    uint32_t count;      // amount of mask_s entries following
    mask_s data[1];      // the actual data
} maskdata_s;
```
When a background has no mask, this entry will be 4 bytes in size with a count of 0.

## JPEG background
Nothing much to say about this. It's a standard 320x240 JPEG image for the background.

## Mask palette
This data is only used when a background uses a full screen mask (indicated by a type ID of 8). When this is used, it's stored as PlayStation cluts, with 16 bits to represent each color.

## Mask graphics