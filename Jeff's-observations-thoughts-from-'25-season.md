* Controlled movements (as supposed to manual movements) bring higher motor speeds, accelerations, and therefore forces. The robot needs to be able to handle these forces well. Flexing, bending, moving, and backlash all reduce the ability for the software to precisely position effectors. Examples seen:
  * stickiness in elevator made control difficult as stickiness 
  * reinforcing the elevator made motion smoother but invalidated all of the control parameters
  * a gearbox with 5 degrees backlash means control to 1 degree is not feasible
* Even with having camera pose estimation (things beyond our control such as wheel slip and impacts will affect the robot's sense of position), having a healthy amount of "slop" makes things easier, especially on intakes. It's easier to line up to within a foot than within an inch. 
* For technical awards, we should focus on a particular award of our choosing and excel at it