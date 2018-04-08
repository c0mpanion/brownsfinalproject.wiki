Final Project Proposal
Team: The Browns
 
**Which algorithms?**
 
• For our final project, we have decided on parallelizing an algorithm scores each collision that has occurred in New York City for severity (given a large open sourced data set from this website: [https://data.cityofnewyork.us/Public-Safety/NYPD-Motor-Vehicle-Collisions/h9gi-nx95](https://data.cityofnewyork.us/Public-Safety/NYPD-Motor-Vehicle-Collisions/h9gi-nx95)). We would also like to parallelize an algorithm that will map collisions based on severity so you can see New York City’s most common places for accidents and how severe accidents are in those locations.
 
**How are they independent?**
 
• The scoring algorithm is independent from other tasks in the sense that we can calculate each collision’s severity without needing to check another collision. Kill rates and fatality rates are included in a single piece of data (a single tuple), so we can calculate a collision’s severity independently from another.
 
• As for the collision severity mapping, as long as we sort collisions using date and time first, we can make separate maps for each minute a collision occurs. These can all happen in parallel since no crash can happen (in theory) at the same date, time, and location. Then, the locations within each map will be unique. Once each map has been created, these maps can be merged using another parallelized algorithm (possibly merge sort). Then, if multiple entries occur for one location, their severities can be added together (we cannot do this in parallel).
 
**Which technique?**
 
• The technique we will use for this project will be running the parallelized parts of the program on more than one GPU.

