Author: Yelu Wang
GTID: 903633026

Description of My PCGTerrain:

This Terrain consists of 3 types of landscape, Mountain, Island, and River. My idea of this terrain was inspired by a scene in Assassin's Creed: Black Flag, where Edward sailed on a ship for the first time in gameplay and travels on water amongst mountains. Here's a break down of my terrain:

1. Mountains. Striking mountains with the color of rock rise steeply from the terrain, dividing the terrain into a curved shape. Their jagged peaks suggesting a rugged and inhospitable environment.
	- These mountains were taken by filtering out the terrain where the height is between 0.45 and 0.62. I luckily found these parameters in the trapezoid function that gives an amazing shape to the mountains, and used them to set the stage for the rest of the terrain.

2. River. Surrounding those mountains is the blue river. The high waves indicates the water is far from peaceful, probably experiencing a storm.
	- I took the height filter with trapezoid function on the part of terrain that is adjacent to the mountains to create the rivers. Instead of adding to its parent terrain, I used subtract to "dig" a lower area for waters to flow.

3. Islands. Islands covered with green grass arise from the center of river, imposing more challenges to any sailor or captain trying to sail through the narrow valley in a storm.
	- I took the height filter with trapezoid function on the part of terrain that is adjacent to the river in terms of height, but is central of the river. I want these islands arise from the water, leaving an even narrower path to sail.