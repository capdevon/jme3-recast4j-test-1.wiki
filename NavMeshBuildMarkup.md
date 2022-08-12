### Description
The NavMesh build markup allows you to control how certain objects are treated during the NavMesh build process, specifically when collecting sources for building.

You can override the area type or specify that certain objects should be excluded from collected sources. The markup is applied hierarchically.

### Properties
<table>
   <tr>
      <td>area</td>
      <td>The area type to use when override area is enabled.</td>
   </tr>
   <tr>
      <td>ignoreFromBuild</td>
      <td>Use this to specify whether the GameObject and its children should be ignored.</td>
   </tr>
   <tr>
      <td>overrideArea</td>
      <td>Use this to specify whether the area type of the GameObject and its children should be overridden by the area type specified in this struct.</td>
   </tr>
   <tr>
      <td>root</td>
      <td>Use this to specify which GameObject (including the GameObject’s children) the markup should be applied to.</td>
   </tr>
</table>

```java
Node worldMap = ...;
NavMeshBuildMarkup markup = new NavMeshBuildMarkup(worldMap.getChild("door_green"), JmeAreaMods.AREAMOD_DOOR);

JmeGeomProviderBuilder m_gbuilder = new JmeGeomProviderBuilder(worldMap);
JmeInputGeomProvider m_geom = m_gbuilder.build(JmeAreaMods.AREAMOD_GROUND, Arrays.asList(markup), new ArrayList<>());
```
