### Declaration
```java
public void setDestination(Vector3f target);
```

### Parameters
<table>
   <tr><td>target</td><td>The target point to navigate to.</td></tr>
</table>

### Description
Sets or updates the destination thus triggering the calculation for a new path.

Note that the path may not become available until after a few frames later. While the path is being computed, pathPending will be true. If a valid path becomes available then the agent will resume movement.

```java
Vector3f targetPos = player.getLocalTranslation();
NavMeshAgent agent;
agent.setDestination(targetPos);
```