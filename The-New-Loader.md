<h3>Hard reset</h3>
In case of weird behaviours and malfunctioning, go to the server folder, into the <code>mods</code> folder and delete the folder <code>literally_chunk_loader</code>, <b>this will erase all the data and perform an hard reset</b> of the world chunks data at server next startup. The server must be off when performing this step.

<h2>Migration guide and troubleshooting</h2>
When migrating from an older version of the mod, it is important to keep in mind that all the data will be erased. The cleanest way of migrating is by performing an <b>hard reset</b>. For this reason, it is a good idea to note down the coordinates of all your Loaders before migrating to this version.    
     
A command capable of locating all placed Loaders has been introduced in this version (see below). However, the command will work only on Loaders that have been placed <b>after</b> the migration, thus, it is recommended to also destroy and place again all the old Loaders in your world.

---

<h2>The Loader GUI</h2>

<p align="center">
  <img width="300" alt="loaderrGUI" src="https://user-images.githubusercontent.com/31132987/106477129-1c7a6a00-64a8-11eb-9319-d51379206107.png">
</p>

The new Loader GUI displays the 25 chunks inside the Loader influenced area. By clicking the corresponding buttons, it is possible to select the chunks to load. It is important to remember that the GUI is oriented always in the same direction, that is North on top, indipendently of the facing direction of the player that opens the GUI.   
The GUI is synced with other Loaders and it updates every time any of the chunks in its range are force loaded.    
When a button is green, the corresponding chunk is force loaded.    
The Loader is considered placed in the central chunk.


<h2><code>lclocate</code> command</h2>
The <code>lclocate</code> command can be used to locate placed Loaders.    

The synthax is: <code>/lclocate *dimension*</code> where dimension: <code>overworld, the_end, the_nether, all</code>.

Keep in mind that the positions returned are *chunk positions*, thus identify the chunk position and not the actual block position of the Loader.

<b>Important</b>  
As explained in the migration guide, this command will identify only the loaders that have been placed in this version, and not on older versions.