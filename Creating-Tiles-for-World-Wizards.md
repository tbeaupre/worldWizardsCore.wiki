# World Wizards Overview
Everything is subject to change as things develop.
###Creating Tiles for an Asset Bundle



To create a **tile** for World Wizards, simply add the **WWMetaData** component to your tile prefab.

World Wizards currently expects all tiles to fit a 10x10 cube and have their pivot at the center of this 10x10 cube. Be sure to configure which walls should be navigable. World Space +Z is considered the North facing wall. To assist in properly setting up tiles, download the TileSetupGuide package which contains an object to make sure your tile's dimensions and walls are setup correctly.


![](/wikiImages/TileGuide.png)
![Alt text](https://github.com/tbeaupre/worldWizardsCore/blob/master/wikiImages/TileGuide.png?raw=true "Optional Title")


Then add this tile prefab to your desired asset bundle and build the asset bundle.


The resulting asset bundle must be located in your Project/AssetBundle/ directory.
World Wizards currently only searches for asset bundles at this locatoin and does not look inside the Windows or OSX folders.



###Using Your newly created Tile in World Wizards

Now that you have created your new World Wizards asset bundle, you probably want to use it in your World WIzards project.



####Create a small script to load your new tile.

    using UnityEngine;
    public class ExampleScript() : Monobehaviour{
    
        void Start(){
            // load up the new tile
        
        }
    
    
    }