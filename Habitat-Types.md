
When designing a habitat for a Pokemon, consult the Vertical Pokedex! But what if you don't quite understand what the Vertical Pokedex wants from you? Well, it helps to know vanilla Pixelmon spawn rules. Pokemon can be effected by...

1. The floor block 
2. Whether there is a roof  
3. What "nearby blocks" exist.

# Floor Blocks  

The block the floor is made of *matters.* To understand spawning in your void overworld, you need to think of blocks as being divided into the following categories:

1. Natural "Land" Blocks - Grass, dirt, stone, granite, raw sandstone, terracotta, etc. This is used for both "Outside" and "Underground biomes.
2. Unnatural Blocks - Bricks, cobblestone, planks, carved sandstone, glazed terracotta, etc. This is used for both "Manmade" and "Manmade" biomes.
3. Treetop - These are almost exclusively leaves. 
4. Water - I hope this is self explanatory.
5. Sand - This is a special category not included in vanilla Pixelmon. All sand is included. Just sand. This is used for both beaches and deserts.

If you are uncertain whether a block is natural or unnatural, you can look in \openloader\data\ghosts\data\pixelmon\config\betterspawnerconfig.json, where the primary categories you want to look at are "land" "structure" and "treetop". 

| Habitat Title | Block Type | Roof? | Nearby Blocks? |
|----|----|----|----|
| Outside | Natural "Land" Blocks | | |
| Manmade | Unnatural Blocks| | |
| Underground | Natural "Land" Blocks |✓| |
| Indoors | Unnatural Blocks | | |
| Treetop| Treetop/Leaves| | |
| Water | Water | | |
| Underground Water |Water |✓| |
| Beach | Sand | | Water|
| Desert | Sand | | No Water >:( |