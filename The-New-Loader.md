<h2>The Loader GUI</h2>

<p align="center">
  <img width="300" alt="loaderrGUI" src="https://user-images.githubusercontent.com/31132987/106477129-1c7a6a00-64a8-11eb-9319-d51379206107.png">
</p>

The new Loader GUI displays the 25 chunks inside the Loader influenced area. By clicking the corresponding buttons, it is possible to select the chunks to load. It is important to remember that the GUI is oriented always in the same direction, that is North on top, indipendently of the facing direction of the player that opens the GUI.   
The GUI is synced with other Loaders and it updates every time any of the chunks in its range are force loaded.    
When a button is green, the corresponding chunk is force loaded.    
The Loader is considered placed in the central chunk.

<h2>Migration guide and troubleshooting</h2>
TODO        

In case of weird behaviours and malfunctioning, go to the server folder, into the <code>mods</code> folder and delete the folder <code>literally_chunk_loader</code>, <b>this will erase all the data and perform an hard reset</b> of the world chunks data at server next startup.