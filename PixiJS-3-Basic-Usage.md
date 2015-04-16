This page details basic Spine animation usage with PixiJS v3.  

**Includes:**  
- Asset loading
- Instantiation
- Animation Playback

**Example Usage Links:**
- [All](http://pixijs.github.io/examples/)
- [Dragon](http://pixijs.github.io/examples/index.html?s=spine&f=dragon.js&title=Dragon)
- [Goblin](http://pixijs.github.io/examples/index.html?s=spine&f=goblins.js&title=Goblin)
- [Pixie](http://pixijs.github.io/examples/index.html?s=spine&f=pixie.js&title=Pixie)
- [Walking](http://pixijs.github.io/examples/index.html?s=spine&f=spineboy.js&title=Walking%20Animation)

**Dragon**
```javascript
var renderer = PIXI.autoDetectRenderer(800, 600);
document.body.appendChild(renderer.view);

// create the root of the scene graph
var stage = new PIXI.Container();

// load spine data
PIXI.loader
    .add('dragon', '_assets/spine/dragon.json')
    .load(onAssetsLoaded);

var dragon = null;

function onAssetsLoaded(loader,res)
{
    // instantiate the spine animation
    dragon = new PIXI.spine.Spine(res.dragon.spineData);
    dragon.skeleton.setToSetupPose();
    dragon.update(0);
    dragon.autoUpdate = false;

    // create a container for the spine animation and add the animation to it
    var dragonCage = new PIXI.Container();
    dragonCage.addChild(dragon);
```