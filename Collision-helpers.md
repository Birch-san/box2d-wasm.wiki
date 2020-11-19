# `b2TestOverlap(2)`

```ts
/** determine if two AABBs overlap */
b2TestOverlap(a: Box2D.b2AABB | number, b: Box2D.b2AABB | number): boolean;
```

Let's make three boxes. From left-to-right, they'll be: 0, 1, 2.  
Each has a side length of 1 meter, and they're lined up edge-to-edge.

<img width="148" alt="image" src="https://user-images.githubusercontent.com/6141784/99731024-30235080-2ab5-11eb-99b8-e1771832b107.png">

We use `b2Shape#ComputeAABB(3)` to compute axis-aligned bounding boxes for each box.  
Then we use `b2TestOverlap(2)` to determine whether those AABBs overlap.

0 overlaps with 1 (just barely; they share an edge).  
0 does not overlap with 2.

```ts
const { b2_dynamicBody, b2AABB, b2TestOverlap, b2BodyDef, b2PolygonShape,
  b2Vec2 } = box2D;
const sideLengthMetres = 1;
const square = new b2PolygonShape();
square.SetAsBox(sideLengthMetres/2, sideLengthMetres/2);

const ZERO = new b2Vec2(0, 0);
const temp = new b2Vec2(0, 0);
const initPosition = (body: Box2D.b2Body, index: number): void => {
  temp.Set(sideLengthMetres*index, 0);
  body.SetTransform(temp, 0);
  body.SetLinearVelocity(ZERO);
  body.SetAwake(true);
  body.SetEnabled(true);
}

const aabbs: Box2D.b2AABB[] = [];
const boxCount = 3;
for (let i = 0; i < boxCount; i++) {
  const bd = new b2BodyDef();
  bd.set_type(b2_dynamicBody);
  bd.set_position(ZERO);
  const body = world.CreateBody(bd);
  body.CreateFixture(square, 1);
  initPosition(body, i);
  const aABB = new b2AABB();
  // the third parameter, childIndex, is unused in b2PolygonShape's implementation of ComputeAABB
  square.ComputeAABB(aABB, body.GetTransform(), 0);
  aabbs.push(aABB);
}
console.log(b2TestOverlap(aabbs[0], aabbs[1])); // true; 0's right edge overlaps 1's left edge
console.log(b2TestOverlap(aabbs[0], aabbs[2])); // false; 0's right edge is a meter horizontally left of 2's left edge
```