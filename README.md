# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:02-11-2026

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
STEP-1: Start the Sketch Command
Open Autodesk Fusion 360.
Create a new design.
Select Solid > Create > Create Sketch to begin the modelling process.
<img width="676" height="707" alt="Screenshot 2026-11-16 015952" src="https://github.com/user-attachments/assets/22a8f65a-7f65-49ae-8f7b-bbcb4262d987" />

STEP-2: Select the Sketch Plane
Select the XZ Plane (top plane) from the Origin section for the top view.
<img width="235" height="250" alt="Screenshot 2026-11-16 181952" src="https://github.com/user-attachments/assets/be9753b5-cb05-4fa9-ace5-fb377c219542" />

The sketching workspace will appear on the selected plane.
Make sure the origin is visible before starting the sketch.

STEP-3: Create the Top View Outline (Lug Plates and Centre Body)
Select Sketch > Rectangle > Centre Rectangle.
<img width="272" height="475" alt="Screenshot 2026-11-16 015558" src="https://github.com/user-attachments/assets/fe0fc312-7fea-4026-8f5e-423c58291a97" />

Click on the origin and draw a rectangle 220 mm (length) × 150 mm (width). This is the central body.
Select Sketch > Circle > Centre Diameter Circle.
<img width="592" height="491" alt="Screenshot 2026-11-16 020302" src="https://github.com/user-attachments/assets/d1ec533d-8050-4ccc-b29b-47a2da9ebe0a" />

Draw one circle at 150 mm to the left of the origin and one at 150 mm to the right, both on the horizontal centre line. These are the lug end circles.
Use the Line tool to draw the two 150 mm wide lug outlines. Draw the horizontal edges from the central body out to each lug and join them with the R60 end arc.
Use Sketch > Arc > Centre Point Arc to draw the R60 end arc, centred on each lug centre, so the lug ends are rounded.
Trim the extra lines so that the lug plate and central body form one closed profile.
<img width="227" height="326" alt="Screenshot 2026-11-16 020603" src="https://github.com/user-attachments/assets/313a2b7c-19ee-46b5-90dd-2fac72a0ddc5" />

STEP-4: Create the Holes in the Top View
Select Sketch > Circle > Centre Diameter Circle.
Click on the left lug centre (150 mm from the origin), enter Ø40 mm, and press Enter.
Repeat at the right lug centre with Ø40 mm.
Click on the origin, enter Ø20 mm, and press Enter to create the centre hole.
Make sure the three circles lie exactly on the horizontal centre line.
<img width="727" height="813" alt="Screenshot 2026-11-17 162452" src="https://github.com/user-attachments/assets/4425dd0a-74bc-4482-a02c-8faed5fcf00d" />

STEP-5: Create the Front View Sketch (Arch)
Click Finish Sketch, then start a new sketch on the XY Plane (front plane).
<img width="480" height="263" alt="Screenshot 2026-11-16 223618" src="https://github.com/user-attachments/assets/eca7e158-3525-4324-b3ac-4ca053e64782" />

Draw a Centre Point Arc (semicircle) of R110 centred on the origin, going from −110 mm to +110 mm on the X-axis.
<img width="240" height="342" alt="スクリーンショット 2026-12-06 091331" src="https://github.com/user-attachments/assets/71f2867d-7508-415d-bbef-655266572634" />

Close the arch with a horizontal line along the base.
Select Sketch > Rectangle > Two-Point Rectangle.
Draw a 120 mm wide × 60 mm high rectangle at the bottom centre of the arch. This is the inner slot.
Draw a 30 mm high plate rectangle on each side of the arch, extending out to the 420 mm overall length. This is the lug plate thickness.
Make sure all profiles are properly connected.

STEP-6: Apply Dimensions and Constraints
Select Sketch > Sketch Dimension.
<img width="707" height="641" alt="スクリーンショット 2026-12-06 162715" src="https://github.com/user-attachments/assets/82179b80-8288-4fab-aa16-386e1d44b550" />

Apply the dimensions: 220 × 150 (body), 300 (between hole centres), 420 (overall), R60, R110, 120 × 60 (slot), 30 (plate), Ø40 and Ø20.
Apply suitable constraints such as Horizontal, Vertical, Coincident, Concentric, Symmetric, and Equal.
Check that the sketch is fully constrained (the lines turn black).

STEP-7: Finish the Sketch
After completing all the required 2D profiles, click Finish Sketch.
Check whether all the sketch profiles are properly closed.
Stay in the Solid workspace to begin creating the 3D model.

STEP-8: Extrude the Lug Plates
Select Solid > Create > Extrude.
<img width="665" height="711" alt="Screenshot 2026-11-16 020756" src="https://github.com/user-attachments/assets/d4e2404a-b83e-414f-9663-427e844c3b9b" />

Select the two lug profiles from the top view sketch (not the Ø40 holes).
Enter an extrusion distance of 30 mm.
Check that the direction is upward so the lug bottom is at Y = 0.
Select the operation New Body and press Enter.

STEP-9: Extrude the Arch Portion
Select the Extrude command.
Select the R110 arch profile from the front view sketch.
Set Direction to Symmetric and enter a distance of 150 mm (75 mm on each side).
Select Join so that the arch connects with the lug plates.
<img width="743" height="542" alt="スクリーンショット 2026-12-06 171838" src="https://github.com/user-attachments/assets/e39427d0-c7a4-4420-bea0-8e8be2e3146f" />

Press Enter to complete the operation.

STEP-10: Cut the Slot and Holes
Select Extrude and choose the 120 × 60 slot rectangle.
Set Operation to Cut and Extent to All (or 150 mm symmetric), then press Enter.
Select Extrude again and choose the two Ø40 circles. Set Operation to Cut with a distance of 30 mm (through the lug plates).
Select the Ø20 circle, set Operation to Cut, and extend it from the top of the arch down to the slot.
Press Enter to complete each cut.

STEP-11: Inspect the 3D Component
Rotate the model using the ViewCube.
Check the front, top, and side views and compare them with the drawing.
Verify the 420 mm overall length, 110 mm height, 30 mm lug thickness, and the 120 × 60 slot.
Verify that the two Ø40 lug holes and the Ø20 centre hole are correct.
Make corrections if any features are not properly aligned.

STEP-12: Save the Component
Click on the Save option.
<img width="725" height="372" alt="スクリーンショット 2026-12-06 091807" src="https://github.com/user-attachments/assets/3761b25f-638c-4b40-bbe5-2eb07008b48f" />

Enter a suitable name for the component (for example, "Arch Bracket").
Select the required location and save the design.
## INPUT:
<img width="800" height="676" alt="Screenshot 2026-11-16 031646" src="https://github.com/user-attachments/assets/1fa4a275-05dc-4e7e-b845-15d2a42a0f87" />
## OUTPUT
<img width="1025" height="715" alt="Screenshot 2026-11-16 031725" src="https://github.com/user-attachments/assets/50505f96-f584-4af2-9dec-f13659baf333" />



## OUTPUT:
<img width="1021" height="707" alt="Screenshot 2026-11-16 031912" src="https://github.com/user-attachments/assets/8a90f9f2-1592-4c39-b33c-f2e86397a330" />

## RESULT:
Thus, 3D model is created from orthographic projection.
