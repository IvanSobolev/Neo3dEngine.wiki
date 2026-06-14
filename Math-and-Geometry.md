[English](Math-and-Geometry) | [Русский](Math-and-Geometry-RU)

# Mathematics & Geometry

This section details the custom mathematical foundation of Neo 3D, describing basic vectors, rotation mechanics, the ray-triangle intersection algorithm, and spatial optimization.

---

## Core Math Structures

The engine does not rely on standard system mathematics, but implements its own low-overhead structures: `Vector3`, `Vector2`, and `Ray`.

### Vector3 Design Decisions
Unlike standard vectors, `Vector3` implements an explicit operator overload for dot and cross products to optimize the performance of raytracing expressions:

* **Dot Product Overload (`*` Operator)**: The multiplication operator between two `Vector3` instances is overloaded to calculate the scalar dot product instead of element-wise multiplication:
  ```csharp
  public static float operator *(Vector3 a, Vector3 b)
  { 
      return a.X * b.X + a.Y * b.Y + a.Z * b.Z; 
  }
  ```
* **Cross Product (`Vector3.Cross`)**: Calculates a vector perpendicular to the plane of two vectors:
  ```csharp
  public static Vector3 Cross(Vector3 a, Vector3 b)
  {
      return new Vector3(
          a.Y * b.Z - a.Z * b.Y,
          a.Z * b.X - a.X * b.Z,
          a.X * b.Y - a.Y * b.X
      );
  }
  ```
* **Normalization (`Norm`)**: Converts the vector into a unit vector pointing in the same direction:
  ```csharp
  public Vector3 Norm() => this / this.Length();
  ```

---

## Coordinate Spaces & Euler Rotations

The engine transforms coordinate spaces sequentially along the X, Y, and Z axes. The global rotation of any object is a combination of local and global rotation properties:

$$\text{TotalRotation} = \text{LocalRotate} + \text{GlobalRotate}$$

When transforming vertices in `Object3d.UpdateGeometry()`, every local vertex is rotated and then translated to its world position:

```csharp
_worldVertices[i] = (_localVertices[i].Rotate(totalRot)) + Position;
```

### Rotation Implementation
The `Vector3.Rotate` method applies individual axial rotation matrices sequentially:

1. **RotateX**:
   $$Y' = Y \cos(\alpha) - Z \sin(\alpha)$$
   $$Z' = Y \sin(\alpha) + Z \cos(\alpha)$$
2. **RotateY**:
   $$X' = X \cos(\alpha) + Z \sin(\alpha)$$
   $$Z' = -X \sin(\alpha) + Z \cos(\alpha)$$
3. **RotateZ**:
   $$X' = X \cos(\alpha) - Y \sin(\alpha)$$
   $$Y' = X \sin(\alpha) + Y \cos(\alpha)$$

Additionally, `RotateInverse` executes rotations in reverse order with negative angles to support backward transformations (e.g., world-to-local transitions).

---

## Ray-Triangle Intersection: Möller–Trumbore

The core of the engine's polygon rendering is the Möller–Trumbore algorithm, implemented in `Triangle.GetRenderData`. It calculates the intersection parameters of a ray with a 3D triangle without calculating the plane equation.

### Backface Culling
Before performing coordinate transformations, the algorithm evaluates if the triangle faces away from the camera. If the dot product of the geometric normal and the ray direction is positive, calculations are aborted:

```csharp
Vector3 E1 = v1 - v0;
Vector3 E2 = v2 - v0;
Vector3 geometricNormal = Vector3.Cross(E1, E2);

if (geometricNormal * ray.RayDirection > 0)
{
    return RenderData.NoRender;
}
```

### Intersection Stages
1. **Parallelism Check**: Calculates the determinant (`det`). If the determinant is close to zero, the ray is parallel to the triangle plane:
   ```csharp
   Vector3 P = Vector3.Cross(ray.RayDirection, E2);
   float det = E1 * P;
   if (Math.Abs(det) < 1e-6) return RenderData.NoRender;
   ```
2. **U-Barycentric Coordinate**: Evaluates if the intersection point lies along the $E1$ projection:
   ```csharp
   float invDet = 1.0f / det;
   Vector3 T = ray.RayStart - v0;
   float u = T * P * invDet;
   if (u < 0 || u > 1) return RenderData.NoRender;
   ```
3. **V-Barycentric Coordinate**: Evaluates if the intersection point lies within the triangle boundaries along the $E2$ projection:
   ```csharp
   Vector3 Q = Vector3.Cross(T, E1);
   float v = ray.RayDirection * Q * invDet;
   if (v < 0 || u + v > 1) return RenderRender.NoRender;
   ```
4. **Distance Parameter ($t$)**: Calculates the distance along the ray to the intersection point. If negative, the intersection is behind the ray origin:
   ```csharp
   float intersection = E2 * Q * invDet;
   if (intersection < 0) return RenderData.NoRender;
   ```

---

## Spatial Optimization: Bounding Sphere

Traversing every face on high-poly models like `.obj` files in $O(N)$ is a heavy bottleneck for CPU raytracing. Neo 3D optimizes this by performing a preliminary ray-sphere intersection check before executing detailed triangle tests.

<img width="1036" alt="Ray Cast" src="https://github.com/user-attachments/assets/81863ab0-e9cc-4ce8-81d4-e7719c3b362d" />

### Pre-Calculation
During `Object3d` instantiation, the engine evaluates the farthest vertex from the local origin to define the bounding sphere radius `_boundingRadius`:

```csharp
foreach (var v in _localVertices)
{
    float dist = v.Length();
    if (dist > _boundingRadius) _boundingRadius = dist;
}
```

### Intersection Check
Inside `Object3d.GetRenderData`, the engine projects the vector from the ray origin to the mesh position onto the ray direction to compute the shortest squared distance `d2` to the ray. If this distance is greater than the squared bounding radius `r2`, it discards the model instantly:

```csharp
Vector3 L = Position - ray.RayStart;
float tca = L * ray.RayDirection;
float d2 = L * L - tca * tca;
float r2 = _boundingRadius * _boundingRadius;

if (d2 > r2) return RenderData.NoRender;
```