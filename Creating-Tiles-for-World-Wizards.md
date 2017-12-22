This process is subject to change as development of World Wizards is ongoing.

## Project Setup
Create an empty Unity Project or Open an existing Unity Project.
Clone the [core repository](https://github.com/tbeaupre/worldWizardsCore) into your Assets folder. This is where all the World Wizards code exists.
Clone the [resources repository](https://github.com/brianjkd/WWResources) into your project. This contains prefabs, scenes, material, and other resources specific to World Wizards.

## External Dependencies
The following dependencies must be imported into your Unity Project for everything to work and compile.
1. World Wizards currently depends on this [library](https://www.assetstore.unity3d.com/en/#!/content/11347) for JSON Parsing.
1. World Wizards currently depends on Steam VR [Plugin](https://www.assetstore.unity3d.com/en/#!/content/32647).

## WWMain Setup
In the resources folder, there is a prefab called [WW_Main]. This has a component, WWMain, which is set execute before all other scripts. This is used to initialize managers and will be used as the main entry way into WorldWizards applications. This prefab needs to be placed into your Unity Scene to access World Wizards functionality, for example communicate with the World Wizards Scene Graph.

## Creating a Tile
To create a **tile** for World Wizards, simply add the **WWResourceMetaData** component to your tile prefab.

World Wizards currently expects all tiles to fit a 10x10 cube and have their pivot at the center of this 10x10 cube. Be sure to configure which walls should be navigable. World Space +Z is considered the North facing wall. To assist in properly setting up tiles, download and import the **TileSetupGuide** unitypackage which contains a model to make sure your tile's dimensions and walls are setup correctly. The TileSetupGuide is available in the wikiResources [folder](https://github.com/tbeaupre/worldWizardsCore/blob/master/wikiResources/) of this repository.

![](https://github.com/tbeaupre/worldWizardsCore/blob/master/wikiResources/TileGuide.png?raw=true "Optional Title")


Then add this tile prefab to your desired asset bundle and build the asset bundle using Unity's AssetBundle Browser.


The resulting asset bundle must be located in your Project/AssetBundle/ directory.
World Wizards currently only searches for asset bundles at this location and does not look inside subfolders like the Windows or OSX folders.


## Using Your Newly Created Tile in World Wizards

Now that you have created your new World Wizards asset bundle, you will probably want to use it in your World Wizards project.

First, create an empty GameObject in your Unity scene. Add the **SceneGraphController** component to this empty GameObject.
Next, create the following script and attach it to your empty GameObject as well. Note, this script uses the **ww_basic_assets** Asset Bundle and instantiates the **tile_wallbrick** tile. Replaces these two strings in the Example script with your AssetBundle name and tile name. Or, you can leave the script as is and use the ww_basic_assets available in this repo [folder](https://github.com/tbeaupre/worldWizardsCore/blob/master/wikiResources/) by moving them to your Project/AssetBundles folder. Note, this asset bundle was created on a Mac and may have shader/ material issues on a Windows machine.

## Create a Small Script to Load Your New Tile.

    using UnityEngine;
    using WorldWizards.core.controller.level;
    using WorldWizards.core.controller.level.utils;
    using WorldWizards.core.entity.coordinate;
    using WorldWizards.core.entity.gameObject;
    using WorldWizards.core.manager;

    namespace WorldWizards.core.experimental
    {
        /// <summary>
        ///     Example script for loading a tile from an asset bundle, instantiating it, and adding it to the SceneGraph.
        /// </summary>
        public class Example : MonoBehaviour
        {
            private readonly string assetBundleName = "ww_basic_assets"; // the exact name of the Asset Bundle
            private readonly string assetName = "tile_wallbrick"; // the exact name of the tile inside of the Asset Bundle

            private void Start()
            {
                // create a coordinate to place the tile 
                var coordinate = new Coordinate(0, 0, 0);
                // create the data needed to instantiate this tile
                WWObjectData tileData =
                    WWObjectFactory.CreateNew(coordinate, string.Format("{0}_{1}", assetBundleName, assetName));
                // instantiate the tile in the world
                WWObject tile = WWObjectFactory.Instantiate(tileData);
                // add the newly created tile to the SceneGraph
                ManagerRegistry.Instance.sceneGraphManager.Add(tile);
            }
        }
    }