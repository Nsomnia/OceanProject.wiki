To use the buoyancy code from the plugin for an object, you will first need to create a new blueprint based on Actor. Open up the blueprint and in the components tab first add a _**StaticMesh**_ Component, and then add a _**BuoyancyForce**_ Component.

Select the Static Mesh component and then in the details panel set the Static Mesh property to the mesh you want to use, such as a boat or other buoyant object. Next scroll down the details panel until you find the Physics section and enable _**Simulate Physics**_.

Now that the mesh is properly set up select the BuoyancyForce Component you created earlier and then in the details panel press the small + sign 4 times to add in 4 test points (more if the object is elongated in one direction). For each point we will be entering a location that is relevant to the parent (static mesh) in a box or rectangular pattern. 

WIP - More will be added shortly