This component is attached to a mobile character in the game to allow it to navigate the Scene using the NavMesh.

### Declaration
```java
public boolean calculatePath(Vector3f targetPosition, NavMeshPath path);
```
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


