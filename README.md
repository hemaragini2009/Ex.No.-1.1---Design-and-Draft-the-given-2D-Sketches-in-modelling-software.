# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.

## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
  
## PROCEDURE
<img width="1920" height="1200" alt="Screenshot (41)" src="https://github.com/user-attachments/assets/95708a46-4d9a-4e8a-9633-32dd93fb4388" />


STEP 1: Create a New Sketch and Construction Reference 
Click Create Sketch and select the XY Plane. 
Select the Line tool (L) and enable Construction mode (X). 
<img width="333" height="531" alt="WhatsApp Image 2026-11-09 at 20 11 05 (2)" src="https://github.com/user-attachments/assets/b4e009b4-871a-48d6-8732-3d323b78f550" />

Draw a vertical construction centerline passing through the origin. 
Draw horizontal construction lines to mark key height positions relative to the main center 
origin: 
Top Center: Vertical offset of 65 mm above the center origin. 
Side Centers: Vertical offset of 26 mm below the center origin. 
Bottom Center: Vertical offset of 26 mm + 24 mm = 50 mm below the center origin. 
Add horizontal construction dimensions for the side centers: 47 mm left and right of the 
vertical centerline. 
STEP 2: Draw Central Geometry 
Switch back to normal lines (X to toggle off Construction). 
Central Pitch Circles & Slots: 
Draw two concentric reference circles from the main center: Ø40 mm and Ø66 mm. 
Create the internal cutout feature with internal rounded slots of radius R6 mm arrayed 
centrally around the Ø40 mm / Ø66 mm reference geometry using Circular Pattern. 
<img width="310" height="154" alt="WhatsApp Image 2026-11-09 at 20 11 03" src="https://github.com/user-attachments/assets/d16c87b3-de2d-47aa-80bc-3cfa4d2b554f" />

STEP 3: Draw Top, Bottom, and Side Circular Hubs 
Top Circles: 
Center at (0, 65): 
Inner hole: Ø20 mm 
Outer arc/circle: Ø32 mm (Radius 16 mm) 
Bottom Circles: 
Center at (0, -50): 
Inner hole: Ø10 mm 
Outer arc/circle: Ø20 mm (Radius 10 mm) 
Left & Right Side Circles: 
Centers at (-47, -26) and (47, -26): 
Inner holes: Ø7 mm (Radius 3.5 mm / labeled as R7 on inner circle) 
Outer arcs/circles: R10 mm (Ø20 mm) 
STEP 4: Add Connecting Tangent Arcs 
Upper Outer Arcs: 
Use the 3-Point Arc or Circle tool to draw arcs connecting the top outer circle (Ø32) to the 
central body region on both sides. 
Apply a Tangent Constraint between each arc and the adjacent circles/arcs. 
Dimension both upper connecting arcs to R64 mm. 
Lower Outer Arcs (Side to Bottom): 
Draw arcs connecting the side outer circles (R10) to the bottom outer circle (Ø20). 
Apply Tangent Constraints to all intersections. 
Dimension both lower connecting arcs to R20 mm. 
Mid Outer Arcs (Side to Central Body): 
Connect the side outer arcs (R10) upward towards the main body with arcs of R20 mm, 
maintaining Tangent relationships on both sides. 
<img width="339" height="458" alt="WhatsApp Image 2026-11-09 at 20 11 04" src="https://github.com/user-attachments/assets/57a4b161-e6c2-458c-945a-fbbc0f6cff47" />


STEP 5: Trim and Finalize 
Select the Trim tool (T). 
<img width="220" height="340" alt="WhatsApp Image 2026-11-09 at 20 11 06 (1)" src="https://github.com/user-attachments/assets/89bd7061-d708-4b23-840b-f7236423ea77" />


Trim away all internal overlapping circular arc segments so that only the outer boundary and 
specified inner profile holes remain. 
STEP 6: After finishing the sketch use finish sketch option to finalize the sketch. 
<img width="264" height="146" alt="WhatsApp Image 2026-11-09 at 20 11 05" src="https://github.com/user-attachments/assets/11cd7cf7-c643-46dc-9bf5-80f14e5d44c0" />

STEP 7: After finishing the sketch switch to drawing mode to plot the sketch in ISO 
standard. 

<img width="343" height="397" alt="WhatsApp Image 2026-11-09 at 20 11 05 (1)" src="https://github.com/user-attachments/assets/35a213ed-02a6-4a32-9943-f76d5f03937d" />
<img width="507" height="538" alt="WhatsApp Image 2026-11-09 at 20 11 06" src="https://github.com/user-attachments/assets/c13804a7-a283-4fb2-8725-fe862975fdaf" />


## SKETCHS
![image](https://user-images.githubusercontent.com/113594316/198208087-87ed794e-5f1c-4583-82e0-f29699dfc305.png)

## OUTPUT
<img width="824" height="960" alt="Screenshot (18)(1)" src="https://github.com/user-attachments/assets/86c92e96-04fb-4041-ae7f-bc8c79f3817f" />
<img width="1920" height="1200" alt="Screenshot (20)" src="https://github.com/user-attachments/assets/08387993-684b-45a4-8cba-d2ae4c0957ce" />




## RESULT
Thus the given sketch is drawn and drafted using fusion 360 tool.
