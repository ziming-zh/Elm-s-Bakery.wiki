# Game Idea 
### Game Proposal from p2team 17

## Group Member:  

* Chongye Yang  

* Ziming Zhou  

* Qijia Liu

## Game Style: Puzzle Solving

## Game Story

The game setting is that the player is a fairy in a bakery. To satisfy the customers' needs for different flavors of desserts, You have to fly between the tubes and push different types of doors to control the flowing and merging of different creams. Think twice before pushing that door since you may never return back again!

## Mechanisms

* Beginning: The stroy begins with 3 ingredients wwhich is **red, blue and green.** Open the valve and transfuse the cream to get different colors|
* Color Mixing Mechanism: 
  The color mixing mechanism follows the *Three Raw Color Mixing Principle* in the daily life, where
  
     * Red + Yellow = Orange
     * Blue + Yellow = Green
     * Blue + Red = Purple
     * When all three raw components exist, the cream becomes milky white


* Target: A grid is considered as one gram of this type of cream. You need to direct certain amount of specific types to the cake machine to make the cake. (to win this level)

* Movement: 

  * Direction: As long as the cream is not blocked by the valve, it will keep going right.
  * Crossroads: If the cream arrives at a crossroad, it will flow into every open fork. (The head of the cream will split to various heads so at last we get several creams with the same length as before)
  * Merging: If two different creams meet with each other, their color will get mixed and a new flavor of cream is produced!

* Magic Power (Features in the latter levels): 

  * Change the cream to a specific type

  * Fly through the valve (neglecting the blade)
  
  * ...

* Valve Type:

  * Double Leave Valve :![Double](https://focs.ji.sjtu.edu.cn/git/SilverFOCS-22/p2team17/src/branch/GS/valve1.png)

    Rotate with respect to the way of pushing. Note that sometimes the Valve could be pushed *Inside the wall* and never function again.

  * Normal Valve: ![Normal](https://focs.ji.sjtu.edu.cn/git/SilverFOCS-22/p2team17/src/branch/GS/valve2.png)

    Controlled by opening and closing

  * ...
## Stop Motion Video

https://focs.ji.sjtu.edu.cn/git/SilverFOCS-22/p2team17/src/branch/stop-motion-video/stop-motion-video.mp4