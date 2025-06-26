## Introduction
This project evaluates the performance cost of different Unity collider types (Box, Sphere, Capsule, Mesh) under increasing load. The main focus is to detect patterns in collision performance and express the findings using Big O notation analysis.

## Testing Environment
The project was developed and tested in Unity 6000.0.35f1, using a custom test scene where objects spawn inside a defined 3D area. Each test used one collider type at a time, with object counts ranging from 100 up to 30,000. The same spawning logic and environment were used throughout all tests to keep conditions consistent.
<br>
* Scripts used: <br>
> Spawner.cs - _Automatically spawns a set number of objects with the selected collider type (Box, Sphere, Capsule, or Mesh). It includes a staticPercentage slider to mix static and dynamic objects._

```csharp
using UnityEngine;

/// <summary>
/// Spawns a number of objects using a selected collider type
/// Options: Box, Sphere, Capsule, and Mesh prefabs
/// </summary>
public class Spawner : MonoBehaviour
{
    public enum ColliderType
    {
        Box,
        Sphere,
        Capsule,
        Mesh
    }

    [Header("Spawner Settings")]
    [SerializeField] private ColliderType colliderType = ColliderType.Box;
    [SerializeField] private int objectCount = 100;
    [SerializeField, Range(0, 100)] private int staticPercentage = 0;
    [SerializeField] private Vector3 spawnAreaSize = new Vector3(10f, 0f, 10f);
    [SerializeField] private float minHeight = 5f;
    [SerializeField] private float maxHeight = 15f;

    [Header("Prefabs")]
    [SerializeField] private GameObject boxPrefab;
    [SerializeField] private GameObject spherePrefab;
    [SerializeField] private GameObject capsulePrefab;
    [SerializeField] private GameObject meshPrefab;

    private GameObject objectParent;

    void Start()
    {
        objectParent = new GameObject("SpawnedObjects");

        GameObject selectedPrefab = GetPrefabForCollider();

        int staticCount = Mathf.FloorToInt(objectCount * (staticPercentage / 100f));

        for (int i = 0; i < objectCount; i++)
        {
            Vector3 pos = new Vector3(
                Random.Range(-spawnAreaSize.x / 2, spawnAreaSize.x / 2),
                Random.Range(minHeight, maxHeight),
                Random.Range(-spawnAreaSize.z / 2, spawnAreaSize.z / 2)
            );

            GameObject instance = Instantiate(selectedPrefab, pos, Quaternion.identity, objectParent.transform);

            if (i < staticCount)
            {
                instance.isStatic = true;
                Rigidbody rb = instance.GetComponent<Rigidbody>();
                if (rb != null) Destroy(rb);
            }
            else
            {
                instance.isStatic = false;
                if (!instance.GetComponent<Rigidbody>())
                    instance.AddComponent<Rigidbody>();
            }
        }
    }

    /// <summary>
    /// Returns the prefab based on selected collider type.
    /// </summary>
    private GameObject GetPrefabForCollider()
    {
        return colliderType switch
        {
            ColliderType.Box => boxPrefab,
            ColliderType.Sphere => spherePrefab,
            ColliderType.Capsule => capsulePrefab,
            ColliderType.Mesh => meshPrefab,
            _ => boxPrefab
        };
    }
}
```
<br>

> Logger.cs - _Records the average FPS over a 30-second runtime and writes the result to a .csv file under Assets/Data._

```csharp
using UnityEngine;
using System.Collections.Generic;
using System.Linq;
using System.IO;

/// <summary>
/// Logs average FPS over a defined duration and saves results to a CSV under Assets/Data.
/// </summary>
public class Logger : MonoBehaviour
{
    [Header("Test Info")]
    [SerializeField] private string shape = "Box";      // Set manually per test (Box, Sphere, etc.)
    [SerializeField] private int objectCount = 100;     // Match Spawner count
    [SerializeField] private float logDuration = 30f;   // Time to collect FPS samples

    private List<float> frameTimes = new List<float>();
    private float startTime;
    private bool hasLogged = false;

    private string filePath;

    void Start()
    {
        startTime = Time.time;

        string folderPath = Path.Combine(Application.dataPath, "Data");
        Directory.CreateDirectory(folderPath); // Create folder if it doesn't exist

        filePath = Path.Combine(folderPath, $"{shape}_results.csv");

        // Add headers if the file is new
        if (!File.Exists(filePath))
        {
            File.AppendAllText(filePath, "Shape,ObjectCount,Duration,AverageFPS\n");
        }
    }

    void Update()
    {
        frameTimes.Add(Time.deltaTime);

        if (!hasLogged && Time.time - startTime >= logDuration)
        {
            float avgDelta = frameTimes.Average();
            float avgFPS = 1f / avgDelta;

            string line = $"{shape},{objectCount},{logDuration},{avgFPS:F2}\n";
            File.AppendAllText(filePath, line);

            Debug.Log($"[Logger] Saved: {line.Trim()}");
            hasLogged = true;
        }
    }
}
```

* Tools used:

1. Unity Profiler (to monitor Physics.Simulate and verify collision costs)
2. Excel (for creating charts and trendlines)
3. GitHub Wiki (to write this report and document results)
4. All colliders were tested in a bounded space to encourage contact and simulate real collision load. No advanced optimization (like occlusion culling, grid partitioning, or scene loading tricks) was used so that the results are focused on collider cost alone.

## Experiments Analysis
### Box Collider

<p align="center">
  <img src="https://github.com/user-attachments/assets/b6bd392c-7c2c-4c75-94e4-57eea1caf204" width="500"/>
</p>
<p align="center">
  <em>Figure 1 – Average FPS for BoxCollider vs Object Count</em>
</p>
<br>

Analysis:
- Performance stayed smooth until around **3000 objects**, then FPS started to drop more noticeably as the scene got more crowded.
- BoxColliders use **AABB (Axis-Aligned Bounding Boxes)**, which are cheap to check, with just a few min/max comparisons per axis.
- But when too many objects overlap, Unity has to run extra **narrow-phase checks** even if objects don’t actually collide.
- The trendline shows clear **O(n²)** behavior, with R² at around 0.86, meaning performance scales poorly without optimizations.
- Unity doesn’t automatically use spatial partitioning like **Octrees** or **BVHs**, so each object ends up tested against many others.
- This confirms two key takeaways:
  1. **AABBs are fast**, but only effective when most objects aren’t overlapping.
  2. Without extra systems to limit checks, **performance breaks down quickly** as object count rises.
***
### Box Collider – Static vs Dynamic

<p align="center">
  <img src="https://github.com/user-attachments/assets/392bf6d8-a714-4e5e-93eb-b40a39cc4926" width="500"/>
</p>

<p align="center">
  <em>Figure 2 – FPS at 10,000 BoxColliders with different static/dynamic ratios</em>
</p>
<br>

Analysis:

- This test kept the object count fixed at 10,000 and changed the percentage of objects marked as static.
- FPS improved a lot as more objects were static: from **3.1 FPS** at 0% to nearly **60 FPS** at 100%.
- Unity optimizes static colliders by skipping them in physics calculations like collision checks and rigidbody solving.
- The biggest jump in performance happens between 0% and 50% static, showing how effective this setting is even in mixed scenes.
- This behavior is similar to how spatial trees or culling systems avoid unnecessary checks.
- It also relates to **spatial coherence**, where the engine treats them as invisible if the objects don't move.
- Overall, static colliders help reduce the number of checks and improve performance, especially in dense scenes.

***

### Sphere Collider

<p align="center">
  <img src="https://github.com/user-attachments/assets/b15990f1-fa8e-4ff8-aa0b-33299541b45d" width="500"/>
</p>

<p align="center">
  <em>Figure 3 – Average FPS for SphereCollider vs Object Count</em>
</p>
<br>

Analysis:

- SphereCollider performance was slightly better than BoxCollider across all object counts, especially after 4000 objects.
- Sphere checks are based on **center-to-center distance**, which is simpler and faster than AABB overlap.
- Because spheres are perfectly round, they don’t need rotation or axis checks, which reduces computation even when many of them are in motion.
- The trendline showed a clear **O(n²)** shape with an R² around 0.76, confirming similar scaling, but with a lower per-check cost.
- This shape’s symmetry improves spatial coherence, which helps reduce unnecessary solver activity.
- Overall, SphereColliders offer small performance gains over BoxColliders in high-density scenes, with less overhead in the narrow phase.

***

### Capsule Collider

<p align="center">
  <img src="https://github.com/user-attachments/assets/e96f012f-4d36-49a2-a971-bd8669c1afa4" width="500"/>
</p>

<p align="center">
  <em>Figure 4 – Average FPS for CapsuleCollider vs Object Count</em>
</p>
<br>

Analysis:
- CapsuleColliders performed surprisingly well, sometimes even slightly better than spheres in higher object counts.
- Although their shape is more complex, it reduces jitter and stacking issues, which helps the physics solver stay efficient.
- The trendline followed an **O(n²)** curve with a R² around 0.87, showing expected scaling but with smoother performance.
- Because capsules roll and slide naturally, they generate fewer chaotic contacts, which reduces solver cost even at high densities.
- Overall, CapsuleColliders are a very strong option when smooth movement and stable simulation are needed at a large scale.


***

### Mesh Collider

<p align="center">
  <img src="https://github.com/user-attachments/assets/839aa16e-6744-497c-8acc-befa2c3f1863" width="500"/>
</p>

<p align="center">
  <em>Figure 5 – Average FPS for MehsCollider vs Object Count</em>
</p>
<br>

Analysis:
- MeshColliders had the worst performance overall, with FPS dropping instantly after just a few thousand objects.
- Even with using low-poly convex meshes, the physics engine has to run **triangle-level checks**, which are much heavier than simple bounds.
- The trendline followed an **O(n²)** pattern with a R² of about 0.91, showing consistent performance degradation as objects increased.
- Unlike primitive colliders, MeshColliders can’t rely on fast overlap tests, so they require more detailed geometry comparisons.
- Unity limits convex MeshColliders to 256 triangles, but even below that, they still cost more per object.
- These results confirm that MeshColliders should be avoided in large dynamic systems unless absolutely necessary.

### Profiler Screenshots

<p align="center">
  <img src="https://github.com/user-attachments/assets/495fea9b-853a-40d5-9ed5-104835c2b1e9" width="500"/>
</p>
<p align="center">
  <em>Figure 6 Profiler – BoxCollider at 7500 objects</em>
</p>
<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/8de0f383-175a-47a9-9099-04adbb6090e5" width="500"/>
</p>
<p align="center">
  <em>Figure 7 Profiler – SphereCollider at 7500 objects</em>
</p>
<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/cacb3221-44d2-4621-abe6-987591080e71" width="500"/>
</p>
<p align="center">
  <em>Figure 8 Profiler – CapsuleCollider at 7500 objects</em>
</p>
<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/cfdcb61b-eb0e-42db-a752-1f856330dd88" width="500"/>
</p>
<p align="center">
  <em>Figure 9 Profiler – MeshCollider at 3500 objects</em>
</p>
<br>


## Conclusions

This project confirmed that collider type and scene setup have a major impact on physics performance in Unity. All colliders followed an expected **O(n²)** performance curve as object count increased, due to the growing number of pairwise checks.

Regarding primitive colliders:
- **Sphere** and **Capsule** colliders performed better than **Box**, due to simpler and smoother shapes.
- **MeshColliders** were the slowest, even with low-poly convex meshes, because of expensive triangle-level tests.

The **Static vs Dynamic** test showed that Unity greatly optimizes static colliders by skipping them in physics calculations. Even partially marking objects as static had a big impact on FPS.

In summary:
- Use primitive colliders when possible.
- Minimize the use of dynamic MeshColliders.
- Tag static objects appropriately to reduce physics load.

## References

- Unity Documentation: [Collider Types](https://docs.unity3d.com/Manual/CollidersOverview.html)
- Unity Manual: [Rigidbody and Static Physics](https://docs.unity3d.com/Manual/PhysicsOverview.html)
- Ericson, C. (2004). *Real-Time Collision Detection*. Morgan Kaufmann.
- Dyn4j Blog: [Separating Axis Theorem (SAT)](http://www.dyn4j.org/2010/01/sat/)
- Unity Community Forum discussions on physics cost and collider performance