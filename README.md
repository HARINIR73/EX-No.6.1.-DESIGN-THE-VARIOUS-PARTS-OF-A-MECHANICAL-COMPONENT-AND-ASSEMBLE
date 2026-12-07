# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:18.11.26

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
1.PROCEDURE
STEP 1: Start a new design
1. Open Fusion 360 and create a new design.
2. Save the design with a suitable name, such as Gear Linkage Mechanism.
3. Look at the reference image and identify the main parts: the blue base, two yellow gears, yellow arms, green connecting links, and red frame.
4. Create each part as a separate component if you are building a 3D assembly. This makes it easier to move and connect the parts later.
5. Keep the reference image visible so you can compare the position and orientation of each part as you work.
6.<img width="292" height="227" alt="Screenshot 2026-11-17 203411" src="https://github.com/user-attachments/assets/1f77d73c-91e3-4f0e-aacf-4530b7198556" />
  
STEP 2: Create the blue base
1. Select Create Sketch and choose a flat plane for the base.
2. Draw the base outline to match the shape shown in the reference image. The image shows a broad, dark blue plate with extensions beneath the gear area.
3. Add mounting locations for the gear shafts and frame pivots. Place them so the gears and linkage parts have room to move.
4. Use dimensions from your drawing or assignment if available. The reference image does not show exact measurements.
5. Finish the sketch and extrude it to give the base a suitable thickness.
6. Rename the component Base so it is easy to find in the design browser.
   
STEP 3: Create the two yellow gears
1. Start a new sketch on a plane parallel to the top face of the base.
2. Draw the first gear around the location where its shaft will sit.
3. Create the gear teeth using Fusion 360’s gear tool or the method required by your assignment.
4. Make the second gear with matching tooth size so the two gears can mesh.
5. Position the gears close enough for their teeth to engage, while leaving enough clearance for them to rotate.
6. Extrude both gears to the required thickness and place them above the base.
7. Add a center hole or shaft opening to each gear if the design requires one.
8. Rename the components Gear 1 and Gear 2.
   
STEP 4: Position and connect the gears
1. Place the two gears over their mounting locations on the base.
2. Align each gear’s center with its shaft or pivot location.
3. Set the spacing so the gear teeth meet as shown in the image.
4. Add a Revolute Joint between each gear and the base, using the gear’s center as the rotation axis.
5. Rotate one gear slightly to check that its teeth drive the other gear.
6. Adjust the gear positions if they collide, separate, or fail to mesh properly.
7.<img width="437" height="522" alt="Screenshot 2026-11-17 215440" src="https://github.com/user-attachments/assets/22600876-3759-4d3f-9a53-4462faa17d5d" />
   
STEP 5: Create and attach the yellow arms
1. Start a sketch for the first yellow arm. Draw a long, narrow arm with a pivot hole at each end.
2. Extrude the arm to the required thickness.
3. Create a second arm of similar shape for the other gear.
4. Attach one end of each arm to an off-center crank point on its gear, as shown in the image.
5. Use a Revolute Joint at each crank connection so the arms can pivot as the gears turn.
6. Check that the arms point toward their matching pivot locations on the red frame.
7. Rename the components Arm 1 and Arm 2.
   
STEP 6: Create the green connecting links
1. Sketch a narrow link for each green connecting piece.
2. Add a pivot hole at both ends of each link.
3. Extrude each link to the desired thickness.
4. Position the links between the mechanism’s inner pivots and the corresponding pivots on the red frame.
5. Connect the ends using Revolute Joints so the links can swing during movement.
6. Make sure the links do not overlap the gears, arms, base, or frame.
7. Rename the components Green Link 1 and Green Link 2, if there are two separate links.
   
STEP 7: Create the red frame
1. Sketch the red frame pieces to match their shape and placement in the reference image.
2. Make sure the frame includes pivot locations for the ends of the yellow arms and green links.
3. Extrude the frame pieces to the required thickness.
4. Position the frame around the linkage, leaving enough room for the gears and links to move freely.
5. Attach the frame to the base or supporting pivots using the joint type required by the design.
6. Rename the components Frame 1 and Frame 2 if the frame consists of separate pieces.
   
STEP 8: Assemble the arm and link pivots
1. Connect the outer end of each yellow arm to its matching pivot on the red frame.
2. Connect each green link to its matching frame pivot.
3. Use Revolute Joints at moving connections so the arms and links can rotate.
4. Check that each joint is centered on its pivot hole.
5. If the joint axis points in the wrong direction, edit the joint and correct its alignment.
6. Keep the parts positioned like the reference image, with the arms and links extending between the gears and frame.
7. <img width="437" height="457" alt="image" src="https://github.com/user-attachments/assets/253a9893-e1f3-4455-b6d2-c2a3518266fb" />

   
STEP 9: Check the full assembly
Before testing movement, check the assembly carefully:
- The blue base should support the gears and linkage.
- Both yellow gears should be mounted at their centers.
- The gear teeth should mesh with each other.
- Each yellow arm should connect to an off-center crank point on a gear.
- The green links should connect the inner pivots to the red frame.
- The red frame should be connected at the shown pivot points.
- Moving parts should not overlap or pass through one another.
 - <img width="430" height="481" alt="image" src="https://github.com/user-attachments/assets/dca7c77a-4145-48ee-b7cc-e91540845d7d" />

  
STEP 10: Test the gear motion
1. Use Drive Joint on one gear’s revolute joint, or drag the gear gently if the assembly allows it.
2. Turn the gear slowly and observe the second gear.
3. Check that both gears rotate smoothly and that the yellow arms follow their crank points.
4. Watch the green links and red frame pivots as the arms move.
5. Stop the motion if parts collide, separate, or become locked.
6. Adjust the joint positions, gear spacing, or link lengths as needed.
7. <img width="463" height="557" alt="Screenshot 2026-12-06 153828" src="https://github.com/user-attachments/assets/26e89bbd-d167-4271-9c1e-f50db9114ded" />

   
STEP 11: Inspect and save the finished design
1. Rotate the view to compare the assembly with the angled reference image.
2. Check that the colors and component positions match the image: blue base, yellow gears and arms, green links, and red frame.
3. Inspect the assembly from above and from the side to check that the parts sit at the correct heights.
4. Confirm that all intended pivot joints can move and that the gears remain meshed.
5. Save the design.
6. If your assignment requires it, create a drawing or take screenshots of the finished assembly and its moving parts.
7. <img width="1618" height="95" alt="Screenshot 2026-11-16 024154" src="https://github.com/user-attachments/assets/791c6279-9a91-43be-8787-39bf02de7359" />

## INPUT: 
<img width="817" height="370" alt="Screenshot 2026-12-06 223804" src="https://github.com/user-attachments/assets/4b433ad4-11dd-4699-aa23-ef77002b66b3" />



## OUTPUT:
<img width="985" height="701" alt="image" src="https://github.com/user-attachments/assets/72f86ecb-71e3-4436-8c36-f584a7008e63" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
