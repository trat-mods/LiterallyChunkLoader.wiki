# Loader  
This mod is implemented by extending and tweaking the Vanilla functionalities of force loading, making it light and fast.  
The Loader will keep an area of **5x5** chunks force loaded, that means that game mechanics such as random ticks and entities will remain active in that area. Keep in mind however that mob spawning occurs only when a player is in the loaded chunks, hence mobs do not spawn in loaded chunks if there is no player in range.
It is not possible to place multiple Loaders in areas that overlap themselves.
A Loader can be active or inactive.    

Data are stored on the physical server side, that means that in a multiplayer enviroment only the physical server will have stored the data of the chunks that need to be force loaded.  
The path of the data is:  `mods/literally_chunk_loader/<WorldName>/chunks.data`


**Loaders can be picked up only with Silk Touch enchantement**

**Tips**    
* To retrieve the currently active force loaded chunks, use the Minecraft command:   
`/forceload query` 
* Remember that its always possible to *hard reset* the force loaded chunks with the Minecraft command:  
`/forceload remove all`   
**Warning**: this command will remove all the force loaded chunks regardless of the state of all the Loaders in the whole map

---

## Recipe
![recipeLoader](https://user-images.githubusercontent.com/31132987/80126114-e8762e00-8592-11ea-97ae-04ca2284bba6.png)
