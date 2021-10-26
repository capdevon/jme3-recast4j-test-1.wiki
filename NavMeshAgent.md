This component is attached to a mobile character in the game to allow it to navigate the Scene using the NavMesh.

## NavMeshAgent.calculatePath

### Declaration
```java
public boolean calculatePath(Vector3f targetPosition, NavMeshPath path);
```

### Parameters
<table>
   <tr><td>targetPosition</td><td>The final position of the path requested.</td></tr>
   <tr><td>path</td><td>The resulting path.</td></tr>
</table>

### Returns
boolean True if a path is found.

### Description
Calculate a path to a specified point and store the resulting path.
This function can be used to plan a path ahead of time to avoid a delay in gameplay when the path is needed. Another use is to check if a target position is reachable before moving the agent.

```java
Vector3f targetPos;
NavMeshAgent agent;

NavMeshPath navPath = new NavMeshPath();
agent.calculatePath(targetPos, navPath);

if (navPath.getStatus() == NavMeshPathStatus.PathComplete) {
    agent.setPath(navPath);
}
```

## NavMeshAgent.raycast

### Declaration
```java
public boolean raycast(Vector3f targetPosition, NavMeshHit hit);
```

### Parameters
<table>
   <tr><td>targetPosition</td><td>The desired end position of movement.</td></tr>
   <tr><td>hit</td><td>Properties of the obstacle detected by the ray (if any).</td></tr>
</table>

### Returns
boolean True if there is an obstacle between the agent and the target position, otherwise false.

### Description
Trace a straight path towards a target position in the NavMesh without moving the agent.

This function follows the path of a "ray" between the agent's position and the specified target position. If an obstruction is encountered along the line then a true value is returned and the position and other details of the obstructing object are stored in the hit parameter. This can be used to check if there is a clear shot or line of sight between a character and a target object.

```java
Vector3f targetPos;
NavMeshAgent agent;

NavMeshHit hit = new NavMeshHit();

if (!agent.raycast(targetPos, hit)) {
    // Target is "visible" from our position.
}
```




