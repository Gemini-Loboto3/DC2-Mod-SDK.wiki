Most data in the game files is stored inside containers that behave like archives, containing several types of information.

```cpp
// dino crisis 2 psx entries
enum GEntryType
{
	GET_DATA,		// plain data
	GET_TEXTURE,		// stripped TIM pixel
	GET_PALETTE,		// stripped TIM clut
	GET_SNDH,		// VAG header 'Gian'
	GET_SNDB,		// VAG body
	GET_SNDE,		// tracker music
	GET_UNK,		// unknown usage
	GET_LZSS0,		// compressed data
	GET_LZSS1		// compressed texture
};

// dino crisis 2 pc entries
enum GEntryTypePC
{
	GPC_DATA,		// plain data
	GPC_TEXTURE,		// swizzled texture
	GPC_PALETTE,		// color information
	GPC_SOUND,		// info+riff samples (replaces SNDH+SNDB)
	GPC_MP3,		// music
	GPC_LZSS0,		// compressed data
	GPC_LZSS1,		// compressed texture
	GPC_FONT,		// used for the 28x28 font
	GPC_LZSS2,		// large masks
};
```