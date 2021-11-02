### Declaration
```java
public boolean samplePosition(Vector3f center, float range, Vector3f result) {
```

### Parameters
<table>
   <tr><td>center</td><td>The origin of the sample query.</td></tr>
   <tr><td>range</td><td>Sample within this distance from center.</td></tr>
   <tr><td>result</td><td>Holds the resulting location.</td></tr>
</table>

### Returns
boolean True if the nearest point is found.

### Description
Finds the nearest point based on the NavMesh within a specified range.

```java
float range = 4;
Vector3f point = new Vector3f();

NavMeshAgent agent;

if (agent.samplePosition(character.getWorldTranslation(), range, point)) {
    agent.setDestination(point);
}
```