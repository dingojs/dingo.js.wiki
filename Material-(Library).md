Material is a sophisticated library that the Dingo.js website actually uses! It attempts to mimic material design and allows content to be displayed and moved in natural ways. There are a few ways of interacting with material. All values are in %.
In order to create a material, use:
```javascript
var test=addelem("id",material,{});
```
In order to move a piece of material, use:
```javascript
test.move(x,y,z);
```
In order to change the dimensions of a piece of material:
```javascript
test.transnform(w,h);
```