# EX No.5.1.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:01-12-2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

### STEP-1: Set up the design

Open Fusion 360 and start a new design.
Set the units to mm and save the file as Ex 5.1.

STEP-2: Sketch the base outline

Select Create Sketch and pick the XY (top) plane.
Draw a Center Rectangle of 176 × 110 mm at the origin.
Use Fillet to round the corners into the stadium shape shown in the top view.
Click Finish Sketch.

STEP-3: Extrude the base flange

Press E and select the outline.
Enter the flange thickness shown in the front view (about 8 mm) and press Enter.

STEP-4: Build the tapered body

Create a sketch on the top face of the flange.
Draw the smaller body outline inside the base.
Extrude it up to the full height with Join, using a Taper Angle so the sides slope inward as in the front view.

STEP-5: Raise the central boss

Create a sketch on the top face of the body.
Draw a Ø85 circle at the origin.
Extrude it upwards to the overall height of 65 mm with Join.

STEP-6: Cut the stepped bore

Create a sketch on the top face of the boss.
Draw a Ø44 circle and extrude it with Cut to the first step depth.
Draw a Ø40 circle on the step face and cut it to the next depth.
Draw a Ø20 circle at the bottom and cut it through with All.

STEP-7: Drill the mounting holes

Create a sketch on the top face of the flange.
Draw four Ø10 circles at the corners, on the 65 mm spacing.
Extrude with Cut using All, then add counterbores if the section view shows them.

STEP-8: Add the side lugs and holes

Sketch the small triangular lugs on the top and bottom of the boss.
Extrude them with Join, then cut a Ø10 hole in each.
Sketch the two Ø12 holes on the horizontal axis and cut them through.

STEP-9: Add the inner pockets

Create a sketch on the underside of the base.
Draw the dashed pocket shapes from the top view.
Extrude with Cut to the depth shown, leaving the ribs in place.

STEP-10: Fillet the edges

Use Fillet with R2 on the base edges.
Add small fillets at the joints between the boss and body.

STEP-11: Check the model

Use the Measure tool to confirm the length of 176 mm, width of 110 mm and height of 65 mm.
Rotate the model and compare it with the isometric view.

STEP-12: Create the drawing sheet

Go to File > New Drawing > From Design and choose ISO, A3, with a scale that fits, such as 1:1 or 1:2.
Insert the Front, Top, Right and Isometric views.
Add a section view through the centre to show the stepped bore, and add dimensions and centrelines.
Fill in the title block (Ex 5.1) and export as PDF.
## INPUT
![image](https://user-images.githubusercontent.com/113594316/199408705-ed302b2a-90c3-41c0-9cc4-791a93366e2a.png)

## OUTPUT
<img width="1230" height="864" alt="edm 5 1" src="https://github.com/user-attachments/assets/f423c075-4efb-4127-9b29-8a6ac123c7b6" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.


