## Resources
More info: [How to make rig that reacts to gravity or seem to behave physically correct?](https://blender.stackexchange.com/questions/41235/how-to-make-rig-that-reacts-to-gravity-or-seem-to-behave-physically-correct)

## Procedure
From [textiles#58](https://github.com/roboticslab-uc3m/textiles/issues/58#issuecomment-358286067):

After learning how to rig and pose a mesh using bones with this little guy:
![little_guy](https://user-images.githubusercontent.com/1451819/35041854-8c4f19ae-fb86-11e7-886c-1146d251a5eb.png)


I've applied this knowledge to try to pose garments in a certain position to achieve folds. First, I've worked with a sock:
![sock_original](https://user-images.githubusercontent.com/1451819/35042035-43e46330-fb87-11e7-883a-747b704be3a6.png)
![sock_original_render](https://user-images.githubusercontent.com/1451819/35042036-43fca832-fb87-11e7-9713-795c5c6e20a2.png)


Which I have been able to deform to pose it with two different folds (ignore for now the self-intersections of the mesh, I have to improve my fabric simulation skills):
![sock_pose01](https://user-images.githubusercontent.com/1451819/35042037-44133516-fb87-11e7-8e8c-22972dee1b78.png)
![sock_pose01_render](https://user-images.githubusercontent.com/1451819/35042038-4429b7d2-fb87-11e7-9aa7-6691bdd386c7.png)
![sock_pose02](https://user-images.githubusercontent.com/1451819/35042039-444056ae-fb87-11e7-81c9-45fee7d8621d.png)
![sock_pose02_render](https://user-images.githubusercontent.com/1451819/35042040-4455b184-fb87-11e7-9dad-55cacd700b93.png)

This also works for the tee shirt, which (ignoring again the self-intersections), can be folded in a similar way to our work on unfolding:
![teeshirt_pose01_render](https://user-images.githubusercontent.com/1451819/35042042-447c366a-fb87-11e7-9fbc-737e6ae908c5.png)
![teeshirt_pose02_render](https://user-images.githubusercontent.com/1451819/35042043-449627d2-fb87-11e7-87e9-2a0b0d89472d.png)

