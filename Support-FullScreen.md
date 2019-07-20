if you want to support fullscreen.

you can edit the index.html when you build it.

# for Unity2017 & Unity2018

### 1.give a "id" and "size" to webgl-content.

`<div class="webgl-content">`

↓

`<div id="webgl-content" class="webgl-content" style="width: 960px; height: 600px">`

### 2.change gameContainer style

`<div id="gameContainer" style="width: 960px; height: 600px"></div>`

↓

`<div id="gameContainer" style="width: 100%; height: 100%"></div>`

### 3.change fullscreen element target

`<div class="fullscreen" onclick="gameInstance.SetFullscreen(1)"></div>`

↓

`<div class="fullscreen" onclick="document.getElementById('webgl-content').requestFullscreen()"></div>`

# for Unity2019

### 1.give a "id" and "size" to webgl-content.

`<div class="webgl-content">`

↓

`<div id="webgl-content" class="webgl-content" style="width: 960px; height: 600px">`

### 2.change unityContainer style

`<div id="unityContainer" style="width: 960px; height: 600px"></div>`

↓

`<div id="unityContainer" style="width: 100%; height: 100%"></div>`

### 3.change fullscreen element target

`<div class="fullscreen" onclick="gameInstance.SetFullscreen(1)"></div>`

↓

`<div class="fullscreen" onclick="document.getElementById('webgl-content').requestFullscreen()"></div>`

