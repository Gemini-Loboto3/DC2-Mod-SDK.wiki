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