# ME-UY 2223 Dynamics Project - Robotic Arm Dynamics
## Model Justification
The model that I chose to analyze for this assignment was a robotic arm on a cart, a project for NYU Tandon's first-year engineering course -- EG-UY 1004 (Introduction to Engineering and Design). The way that the robot worked is that the base of the arm will rotate while two arm links turned like a hinge. At the end of the arm were two pneumatic pumps that once activated would attach to a small object to carry. The arm was placed on top of a cart, and the whole apparatus was controlled with a wireless controller that we made. Throughout the semester, we experienced many challenges, including but not limited to (and in no particular order):
* Laser-cutting about 20 pieces of 1/8 inch birch wood for the cart's base...
  * ... and then losing one of the pieces
  * ... and also etching the graphic on the front of the cart upside-down. Oops.
* Ordering pipes for the arm links, which turned out to be too heavy, so they had to be 3D printed.
* This project also required me to 3D print for the first time. I did all the designing for the parts in CAD, but it was until my friend from high school visiting me over break who told me that I needed to consider this thing called "Clearance" -- as the material is printed, the final dimensions of the part might differ slightly from the CAD software. Clearance continued to be an issue as we worked to fine-tune it for every single part. By the end of the semester, I would guess there were 20 prints that did not end up fitting with each other. 
* Figuring out how to connect the arm link with the motors available in the class lab (called OpenLab). At first, we tried a part that had a hole on the side for the receiver, but because of the aforementioned problem, it never fit. So we decided to adapt a server horn -- which looks like a propeller -- into the arm link itself. Because the server horn was made to go with the motor, the motor was able to move the arm link.
* Even if we managed to connect the arm links to the motors, it turned out that the motors were too weak to lift the arm. So I redesigned one of the arm joints to hold two motors -- one on each side. Based on a suggestion from one of my teammates, we designed a "counterstring": similar to the counterweight on a crane, a flexible cord made of rubber bands would provide a torque to the upper part of the arm opposite to the torque produced by gravity. This means that the motors would not have to work so hard to move the arm up and down.
* A botched paint-job and a rushed repainting. It still looked great, but the robot did smack me in the face while I was trying to paint it.
* Coding problems -- I, the only one with calculus III knowledge at the time, decided to take it upon myself to attempt to derive the inverse kinematics. (i.e, Instead of the angles of the links deciding the final position of the arm's end, the input is the vector from the base to the end of the arm, and we would have to find out the angles each motor would have to turn at.) After spending several days of my break on that math, it did not end up working. One of my teammates spent several days finding something that *did* work though!
* General difficulties with trying to set up the wireless controller.
* Smoke and a burning smell came out of the robot at one (or two) point(s).
* The night before we were set to present this robot at a poster session, a piece of the robot broke off. Oh no.
All in all, this project was very dear to me. We spent so many days where the three of us worked from when OpenLab opened to its closing, and then continued working on the floor of the library. I would guess that the team had spent a combined 100+ hours on this thing. Considering the Professor's obsession with robotic arms, I decided to use it for this project. Easy, right?
## A Derivation, in a Dynamics Way
I'm choosing three points:
* Point A, an inertial point on the top of the base. The first link rotates around A.
* Point B, a joint at the end of the second base. The second link rotates around B.
* Point C, our point of interest, at the end of the second link.
To derive the velocity, we start with Point A and work to Point B. The velocity of points is given by the formula:
```math
\vec{v}_B = \vec{v}_A + \vec{v}_{BA}
```
In this case, $v_B$ only rotates around A and A is fixed, so:
```math
\vec{v}_B = \vec{v}_{BA} = \vec{\omega}_{BA} \times \vec{r}_{BA}
```
Now, we have:
```math
\vec{v}_C = \vec{v}_B + \vec{v}_{BC}
```
Using the same logic:
```math
\vec{v}_C = \vec{v}_B + (\vec{\omega}_{CB} \times \vec{r}_{CB})
```
Note that $v_B$ does not cancel out because unlike the inertial point A, it is actually moving! So the absolute velocity of C is equal to:
```math
\vec{v}_C = (\vec{\omega}_{BA} \times \vec{r}_{BA}) + (\vec{\omega}_{CB} \times \vec{r}_{CB})
```

Now for the acceleration. Between two points on a link, there exists only the normal and tangential accelerations, given by the formulas:
```math
\vec{a}_n = -\omega^2 \vec{r}
```
```math
\vec{a}_t = \vec{\omega} \times (\vec{\omega} \times \vec{r})  
```
Using the formulas for relative acceleration between points: $`\vec{a_B} = \vec{a}_A + \vec{a}_{BA}`$ and $`\vec{a_C} = \vec{a}_B + \vec{a}_{BC}`$, we get the final acceleration for point C as: 
```math
\vec{a}_C = -\omega^2_{BA} \vec{r}_{BA} + \vec{\omega}_{BA} \times (\vec{\omega}_{BA} \times \vec{r}_{BA}) + -\omega^2_{CB} \vec{r}_{CB} + \vec{\omega}_{CB} \times (\vec{\omega}_{CB} \times \vec{r}_{CB})   
```

## Pain and Suffering
My first idea was to use MATLAB's `smexportonshape` command, which is supposed to import CAD *assemblies* from a CAD software called OnShape, with mates and all, into MATLAB Simscape to be modeled and analyzed. I spent hours of my Thanksgiving Break on this to no avail. I tried the desktop app, and then the browser version of MATLAB. I tried splitting the assembly up into different subassemblies. (The original assembly was still too much for this industry-recognized software, apparently.) When I came back from break, I had spent several hours working with the TA to at least get two parts of the arm to show up in Simscape. They eventually showed up, but then making them move was a different story. A story that I could not figure out. Based on a suggestion from my classmate, I ended up remaking the assembly for the arm in SOLIDWORKS, and then extracted some dynamics out of it. The CAD File from SOLIDWORKS is provided here, as well as a video of the robot's motion from Autodesk Fusion in the `.avi` file. 
### Results
To alleviate at least some of my suffering, this dynamic analysis only considers the arm's motion. I did not simulate the arm as it was moving on the cart, sorry!
#### Moment of Inertia
The picture below shows the output moment of inertia matrices for the arm when all of its links are in the vertical position.  

![Moments of Inertia Data](MomentsofInertia.png)

The values of $P$ show that one axis, $P_x$, has a lower moment of inertia associated with it compared to the other values. This makes sense -- when all the links are vertical and aligned with the base, the shape almost resembles that of a thick-walled cylinder. Using the formulas 
```math
I_z=\frac{1}{2}m(r_2^2 + r_1^2) \rightarrow m=831 \text{g}, r_1=36.83 \text{mm}, r_2 = 20.32 \text{mm} \rightarrow I_z = 735165 \text{g}\cdot\text{mm}^2 
```
```math
I_x = I_y = \frac{1}{12} m \left( 3((r_2^2+r_1^2) + h^2 \right) \rightarrow {m=831 \text{g}, r_1=36.83 \text{mm}, r_2 = 20.32 \text{mm}, h = 756.57 \text{mm}} \rightarrow  I_x = I_y = 40006155 \text{g}\cdot\text{mm}^2 
```
It is clear that $I_z$ should be smaller than $I_x$. This pattern is shown in the Solidworks Data. 
#### The Dynamics 
I extracted the magnitudes of the displacement, velocity, acceleration and their angular counterparts of the end of the arm relative to the origin (the center of the base cylinder). The image shows the graphs. (Unfortunately, I couldn't find out how to increase the font size in this industry-leading software.) 

![From top to bottom, left to right: Displacement, Angular Displacement, Velocity, Angular Velocity, Acceleration, Angular Acceleration](Graphs.png)

There are some peculiarities that I can't explain.
* The angular displacement was zero somehow, even if angular velocity and angular acceleration were non-zero.
* Just by looking the graphs for velocity and angular velocity alone, one would assume that the acceleration would be constant, but the acceleration graphs would disprove that
* Displacement goes to zero for some reason at around $t$=1.3 seconds.

## Special Thanks to...
* The TA for trying to help me with Simscape, even if I ended up using something else.
* My amazing teammates for helping me build this robot. It's now on display in 6 MTC near room 305.

> This project had some AI help, mainly for troubleshooting, where I'd ask about problems I'm having and including screenshots of the problem. It only kind of sort-of helped though. The CAD, video, calculations, and data extraction was done by HI (Human Intelligence).
