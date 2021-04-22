##  Evaluation Proposal:
This repository has the goal to determine and analyze the performance of collision detection algorithms such as Sphere Collision, Box Collision, SAT, and a combination of those with space partitioning using Octrees.

## Justification:
Collision detection is the basis for a wide variety of applications such as video games, physics simulations, engineering, animations (Ericson, C. (2004)). As a game developer, I should be aware of the performance consequences, for the game, by using different colliders/ collision detection algorithms.

## Description
For this evaluation, I have set up different simulations using different collision detection algorithms, within <em>Processing</em> environment, such as:
<ul>
<li> Sphere</li>
<li> Axis Aligned bounding Box</li>
<li> SAT</li>
<li> Combination of Axis Aligned bounding box with SAT</li> 
<li> Octree space partitioning , with depths of 1,2,3,and 4 , together with SAT</li>
<li> Octree space partitioning  width depth of 3 together with Axis Aligned bounding box and SAT</li>
</ul>



### Algorithms analysis
1. Simulation Without Octrees


The simulation involves checking all the pairs of objects for collision.

```
  void DetectCollision(){
    for(int i=0; i< objects.size()-1;i++){
      for(int j=i+1; j<objects.size(); j++){
        CollisionInfo colInfo =collisionDetectionMethod(objects.get(i),objects.get(j));
        if(colInfo!=null){
          ResolveCollision(colInfo);
        }
      }
    }
  }
```
The complexity of collision detection
<em>O(n<sup>2</sup>)</em> = (n-1)*(n-1)  = n<sup>2</sup>-2n+1 

<p><dfn>n</dfn> - number of objects that can collide</p>


| AxisAlignedBoundingBox | Sphere |
| ------------- | ------------- |
| ![AlignedBox](https://user-images.githubusercontent.com/23185316/115377017-82d17780-a1cf-11eb-8f69-124c211dde1e.jpg) | ![Sphere](https://user-images.githubusercontent.com/23185316/115377068-8d8c0c80-a1cf-11eb-8d35-a76afb6637db.jpg) |

Collision Detection of each specific pair has a Complexity of: <em>O(1)</em>

<p>The main complexity comes when we have to compute the bounding box which involves checking all the vertices so:
Bounding volume complexity is: <em>O(n)</em> <br>
<dfn>n</dfn> - number of verticies
</p>
<p>If the objects do not have rotation changed during the simulation we can cache the values. However, in case of rotation being applied, we will have to recalculate the bounding box for AxisAlignedBoundingBox collider </p>

| SAT |
| ------------- |
|![SAT](https://user-images.githubusercontent.com/23185316/115388053-b9ad8a80-a1db-11eb-892a-15855937ce5f.jpg)  | 

O(n + m) = n + m + n*m  
<ul>
<li><dfn>n</dfn> - number of normals of the first mesh</li>
<li><dfn>m</dfn> - number of normals of the second mesh</li>
</ul>


2. Simulation using Octrees:

| Octree with BoundingBox|
| ------------- |
|![OCtree](https://user-images.githubusercontent.com/23185316/115547393-8126b300-a2a6-11eb-83b2-ed871c7402df.png) | 

The complexity of collision detection is:
O(nlog<sub>2</sub>n)

## Hypothesis
* Combination of Octrees together with Axis aligned box and SAT should outperform using just AxisAlignedBoundingBox with SAT. 
* The AxisAlignedBoundingBox should have a similar performance to the Sphere collision detection.
* Increasing the depth of the octree should at some point affect the performance negatively. 


## Performance results and Analysis:
![Performance](https://user-images.githubusercontent.com/23185316/115693225-0621d300-a360-11eb-8945-642141bf2a8d.jpg)

1. Using Octree obviously is faster when comparing "Octree D(3) and axisAlignedBoundingBox" with "axisAlignedBoundingBox". By maintaining the same Framerate the Octree detects collision of 5000 objects vs axisAlignedBoundingBox with only 1450 objects.

2. The strange fact is that using (Octree + Box + SAT) gives similar performance to Box+Sat. By presenting a result of 770 objects-26FPS vs 770objects-28FPS. The main reason that could cause these unexpected results are: Objects overlap multiple subspaces 

3. We can see the performance gains start to diminish by increasing the depth of the octree, the depth of 4 gives similar results to a depth of 3.

Considering conclusions #1 and #2 we can also see that the performance is also affected by how close the objects are to each other (which can cause overlapping with multiple spaces. 

So the next test I intend to perform is by changing the size of the world from 300x300x300 unit to 600x600x600 and check the performance changes compared to previous results. And gave the following result:

![PerformanceBySpace](https://user-images.githubusercontent.com/23185316/115697454-dffe3200-a363-11eb-82a9-ff5290925225.jpg)
<p>So just increasing the distance between objects improved the performance from 770 objects with 26FPS to 1900 objects with 30FPS.</p>

## Refrences
1. Ericson, C. (2004). Real-Time Collision Detection (The Morgan Kaufmann Series in Interactive 3-D Technology) (HAR/CDR ed.). CRC Press. https://www.amazon.com/Real-Time-Collision-Detection-Morgan-C-Ericson/dp/B0040PKLLE