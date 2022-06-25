# Proposal Draft for Team 17

## Group Member:  

* Chongye Yang  

* Ziming Zhou  

* Qijia Liu

## Game Style: Puzzle Solving

## Game Story

The game setting is that the player is a fairy in a bakery. To satisfy the customers' needs for different flavors of desserts, You have to fly between the tubes and push different types of doors to control the flowing and merging of different creams. Think twice before pushing that door since you may never return back again!

## Mechanisms
* Beginning: The stroy begins with 3 ingredients wwhich is red, blue and green. Open the valve and combine them to get different kinds of cream！


* Target: A grid is considered as one gram of this type of cream. You need to direct certain amount of specific types to the cake machine to make the cake. (to win this level)

* Movement: 

  * Direction: As long as the cream is not blocked by the valve, it will keep going right.
  * Crossroads: If the cream arrives at a crossroad, it will flow into every open fork. (The head of the cream will split to various heads so at last we get several creams with the same length as before)
  * Merging: If two different creams meet with each other, their color will get mixed and a new flavor of cream is produced!

* Magic Power: 

  * Change the cream to a specific type

  * Fly through the valve (neglecting the blade)
  
  * ...

* Door Type:

  * Revolving :![revolving](https://focs.ji.sjtu.edu.cn/git/SilverFOCS-22/p2team17/src/commit/3b879ff55e9ab8c9db32b08c5947b7b0d8c270d1/image-20220625153847715.png)

    Rotate with respect to the shaft. Only pushing is allowed, so the standing position of the character is important. 

  * Normal : ![normal](https://focs.ji.sjtu.edu.cn/git/SilverFOCS-22/p2team17/src/commit/3b879ff55e9ab8c9db32b08c5947b7b0d8c270d1/image-20220625155959376.png)

    Can be opened in both sides. Commonly seen at the mouth of the  icing bag

  * ...
## Stop Motion Video

https://focs.ji.sjtu.edu.cn/git/SilverFOCS-22/p2team17/src/branch/stop-motion-video/mechanism-p2-stop-motion-video.mp4