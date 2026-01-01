**Objective**



Accurately draw tight bounding boxes around all relevant traffic-related objects in road images.



**Classes \& Definitions**

**Label		Definition**

Car		Private vehicles and taxis

Bus		Public transport buses

Truck		Lorries and cargo vehicles

Motorcycle	Motorbikes and scooters

Bicycle		Pedal-powered bikes

Pedestrian	Any person walking or standing

Traffic Light	Signal lights controlling traffic



**Bounding Box Rules**



* Boxes must fully enclose the object
* Do not include background
* One box per object
* Overlapping objects → draw separate boxes
* Partially visible objects → label if ≥40% visible



❌ **Do NOT Label**



* Reflections
* Shadows
* Posters or images of vehicles
* Objects inside buildings



**✔ Quality Checklist**



Correct class selected

Box tightly fits object

No missing or duplicate labels

