# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

1. Create a **New Sketch** and change the **Document Settings** from *Part Design* to **Hybrid Design**.
2. Create a sketch on the **Top Plane**. Draw a vertical line of distance `22 mm` from the origin using **Midpoint Line**. At the end of that line, draw another line inclined to a distance of `20 mm`.
3. From the end of the inclined line, draw a horizontal line to a distance of `30.30 mm`, followed by an inclined line to a distance of `18.85 mm`.
4. From that endpoint, draw a vertical line to a distance of `15.98 mm`, then an inclined line of distance `18.85 mm`, a horizontal line of distance `30.39 mm`, and finally an inclined line of distance `20 mm` to close the outer boundary.
5. Use **Sketch Dimension** to ensure the distance between the origin point and the point on the inclined line is `17.60 mm`, and the distance between the `30.39 mm` line and `15.98 mm` line is `14.10 mm`.
6. Create two circles of diameter `3 mm` near the top of the sketch.
7. Use **Sketch Dimension** to fix the position of the two circles by ensuring the distances between each circle and the two adjacent edges are `4 mm` and `2.75 mm`.
8. Create two circles of diameter `3 mm` in the middle section of the sketch and use **Sketch Dimension** to ensure the center-to-center distance between them is `10.30 mm`.
9. Create two circles of diameter `3 mm` near the opposite end of the sketch and use **Sketch Dimension** to set their distances from the adjacent edges to `5 mm` and `4 mm`.
10. Create a central **Circle** of diameter `17 mm` and use **Sketch Dimension** to set the distance between the circle center and the reference edge to `13 mm`.
11. **Extrude** the created profile to a distance of `3 mm` with the operation set to **New Component**, and save/name it as **Base Plate**.
12. Create another component on the **Top Plane**. Go to **Utilities → Add-Ins → Scripts and Add-Ins**, and run the **SpurGear** add-in.
13. Specify the **Gear Module** as `1.125 mm`, **Gear Thickness** as `3 mm`, **Root Fillet Radius** as `0.1 mm`, and **Hole Diameter** as `3 mm`.
14. Create a **Slot** extending from the center of the gear to a distance of `31 mm` and a height/width of `8 mm`. Create an inner circle at the outer end of the slot with a diameter of `3 mm`.
15. **Extrude** the slot arm as a **New Component** (or join with the gear) to a distance of `3 mm` and save it as **Gear Module**.
16. Create a new component on the **Top Plane**. Draw two concentric circles of diameter `7 mm` and `3 mm` at the origin. Draw a line of distance `31 mm` and create the same two circles (`7 mm` and `3 mm` diameters) at its endpoint.
17. Draw a line joining the two outer circles and use the **Mirror** option to mirror it across the centerline. Use **Sketch Dimension** to set the distance between the centerline and the mirrored lines to `1.5 mm`, then use **Trim** to remove unwanted inner lines.
18. **Extrude** the closed profile to a distance of `3 mm` as a **New Component** and name it **Connection Rod**.
19. Create another component on the **Top Plane**. Create a **Center Point Slot** of length `22 mm` and width `10 mm`, and create inner circles of diameter `3 mm` at both slot center points.
20. Use the **Line** tool to extend the gripper arm profile from the slot, using **Sketch Dimension** to ensure the distance between the reference point and the tip point is `34.39 mm` at an angle of `157.67°`.
21. **Extrude** the profile to a distance of `3 mm` as a **New Component** to form the gripper jaw/sharper teeth component.
22. Use **Copy** and **Paste** (or **Paste New**) to duplicate the **Gear Module**, **Connection Rod**, and **Gripper Jaw** components.
23. Assemble all components onto the **Base Plate** using the **Joint** tool under the **Assemble** menu: join the gear modules to the base plate, the connection rods to the gear module arms, and the gripper jaws to the base plate and connection rods. Change the joint motion type from *Rigid* to **Revolute** so the mechanism moves smoothly.
24. Switch to **Drawing** mode, place the orthographic/isometric drawing views, and set the view style to **Shaded**.

### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:

<img width="894" height="478" alt="Screenshot 2026-12-16 095922" src="https://github.com/user-attachments/assets/2fcaa960-8a1e-4928-ae51-9d007fac8fda" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
