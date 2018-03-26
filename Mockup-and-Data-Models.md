The overview of our application user workflow can be viewed on [figma](https://www.figma.com/file/LwekOrpRW9xfdXZFhx99Dbbe/HikAR-View-Sketches-v1).

## Data Models

```
Trailhead: {
	trailhead_id,
	trailhead_image,
	trailhead_id points to a map of trailheads,
	trailhead_id points to a map of annotations
},
 TrailNode: {
	trail_node_id,
	x,
	y,
	altitude
},
Annotation: {
	annotation_id,
	x,
	y,
	altitude,
	gui_stuff
},
User: {
	id,
	name,
	history[]
},
Map: {
	3DTopMapImg,
	PlayerObject
}
```