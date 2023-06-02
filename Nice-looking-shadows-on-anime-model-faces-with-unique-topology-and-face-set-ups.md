# Meet the model: 
If you've used MMD for a while now I'm sure you're familiar with this model
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/4b2a78b3-3f5a-4530-9e2a-0fd5f668fff0)<br></br>
<br>If not, let me introduce you. This is Lat type Miku. She is a unique and cute model. Her uniqueness comes from the way her face is set up.</br>
<br> In order to achieve a certain anime look, the face utilizes back facing faces to make a pocket for the mouth and eyes to float around in. </br>
<br></br>
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/ee649773-3239-4f13-8250-bf6b46be5ea0)
<br>
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/120f617a-aa14-42ad-94bd-ec673c6fe297)</br>

![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/904a7168-437d-427f-a2c6-ce25583358c7)
<br> The draw back to this is that the face is no longer able to be properly shaded via normals and using uv mapped textures will produce errors in certain places. So what can you do but modify the face and potentially lose the unique look or turn off the shadows on it.</br>


# The solution

With all this in mind, a simple and easy solution is to instead create a secondary face mesh and project the shadows from it onto the original face mesh using screenspace uv mapping.

### In PMX Editor
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/dc12975b-c24d-4ae7-b5e1-a46c0ef7f98e)
<br></br> In blender I created the face mesh and imported it into the pmx model after exporting. This new face mesh has spherical normals and no open gaps which is perfect for what I want to do. In some cases this mesh can even be given special uv mapping to either be used directly as the shadowing or for sample a shadow texture. For certain shaders it is important to keep in mind the hierarchy of materials but for this exercise it doesn't matter. 
### In MMD 
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/c0cf8dc2-5fa2-4ec2-8969-b23112c57185)
<br></br> Back in MMD, I've written a new shader for the face mesh, it just simply returns the color as the half lambert shading which we'll use later as the shadow ramp sampling. 
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/148ace6a-4dc8-40d4-9584-96c8f4dbac71)
Lets check in on the original faces mesh with this same code applied... Yikes!
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/91ff7a49-6bf9-44be-9668-da4053dfe6c3)
### Projecting the good shadows
In a different shader we can make MMD/MME create a new render texture based on a specified shader file.
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/aef35f55-2021-427b-a904-6bbee39c96f8)
<br></br> From there it's as easy as constructing the screenspace uvs and sampling the new shadow texture in place of where the half lambert wouldve been before
<br></br>
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/19662d6a-e519-4a56-a85c-056aac751dda)<br></br>
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/2b1a653d-99c6-4923-8045-29da07438e18)<br></br>
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/6e5d0bbc-ee64-4921-95bd-cea573dd6761)<br></br>
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/00ad7029-8d16-4134-b317-7f96f4944305)<br></br>
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/8cd97170-70af-426b-9914-57e5e83e1bff)<br></br>
![image](https://github.com/Manashiku/RandomShaderThings/assets/46613923/ed3eb28d-c17e-4861-919c-24cd9966a3c7)<br></br>
And there it is! This can be expanded and applied to more things than just this!










