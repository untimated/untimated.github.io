---
title: "Collision System : Pt 2"
description: Intersections test between shapes
pubDate: 2026-11-30
updatedDate: 2026-11-30
draft: true
comments: true
---
This should be the final part for collision system, and it already took me two weeks to grasp not only how to intersections between shapes works, but to cull, visualize and giving it a feedback behavior (collision callback). It's quite challenging as you're dealing with 3D space, the technique you learn in books usually had to be modified to calculate the extra dimension.

## Flow & Structure

Let's recap how I structured the collision system around the engine. Last week is about collider registration, inside the cullpass where it fits most. The goal of the registration is simply pushing object who has active collision unto the isolated *collision world* (*physics world*). Now it's about making those collider tested against each other, and It's going to be on It's own collision pass. 

![Collision System Passes](../../assets/image-22.png)

Based on the diagram above we can design the collision pass simply as follow : 

```
void Collision::CollisionPass(double delta_time) {
    // ....

    // ---------- Broad Phase
    world.SortAndSweep();
    
    for(auto & c : world.possible_contacts) {
        
        // ---------- Narrow Phase
        Contact who_contact = c.who->collider.IsCollidingWith(&c.with->collider);
        if(!who_contact.is_coliding) {
            continue;
        }
        Contact with_contact = who_contact;
        with_contact.who  = who_contact.with;
        with_contact.with = who_contact.who;
        with_contact.intersection.contact_normal = -who_contact.intersection.contact_normal;
        c.who->collider.contacts.push_back(who_contact);
        c.with->collider.contacts.push_back(with_contact);

        // ---------- Callbacks
        CollisionCallbacks who_cb = c.who->collider.callbacks;
        CollisionCallbacks with_cb = c.with->collider.callbacks;
        if(who_cb.in_contact) {
            who_cb.in_contact(who_contact);
        }
        // ....

    }
}

```

## Broad Phase

First before reaching any shape tests we need to *cull* or optimize those registered colliders to find potential collisions, It's *Broad Phase* job to determine that. Most standard way to do it is via "Sort and Sweep" or "Sweep and Prune", most books prefer the former term.

![Real Time Collision Detection By Christer Ericson p.337](../../assets/image-23.png)

The core intuition of the algorithm is to analyze the bouding box of each collider by sorting, project the vertex and compare them in 2D plane. Yes It's not the bounding of the mesh, but the bounding of the collider, so you'll need extra helper to calculate that. This technique is based on [Separating Axis Theorem](https://en.wikipedia.org/wiki/Hyperplane_separation_theorem), If I may paraphrase in my own terms : *If you have set of closed set of shapes, then there is a separating line/plane between them with gap. Then, the line orthogonal to that separating line/plane is called **separating axis.*** As programmer we're interested only on separating axis line to ***sort*** part of the `SortAndSweep`. But in my game, I can just test on just single axis (in my case it's Z), otherwise if you follow the book there will be extra algorithm just to pick which axis to choose by variance (how spready it is).

Full Code : 

```
// Sort axis chosen manually (Z axis)
void CollisionWorld::SortAndSweep() {
    // NOTE: Real-Time Collision Detection By Christer Ericson p.337
 
    // --- SORT
    possible_contacts.clear();
    struct SweepEntry {
        Collider * collider;
        Geometry::AABB bound;
    };
    std::vector<SweepEntry> entries;
    entries.reserve(colliders.size());
    for(Collider * collider : colliders) {
        entries.push_back({ collider, collider->GetColliderBoundingBox() });
    }
    auto sort_by_min_z = [](const SweepEntry & a, const SweepEntry & b) {
        return a.bound.min_z < b.bound.min_z;
    };
    std::sort(entries.begin(), entries.end(), sort_by_min_z);

    // --- SWEEP
    // O((n^2)/2) forward nested loop
    for(uint32_t i = 0; i < entries.size(); ++i) {
        auto & ca = entries[i].collider;
        for(uint32_t j = i + 1; j < entries.size(); ++j) {
            auto & cb = entries[j].collider;
            auto & bbox_a = entries[i].bound;
            auto & bbox_b = entries[j].bound;
            if(bbox_a.max_z < bbox_b.min_z) break;
            Geometry::IntersectionResult result = Geometry::Intersect(bbox_a, bbox_b);
            if(result.intersect) {
                // potential contact
                Contact new_contact = {};
                new_contact.is_coliding = false; // keep false, test on narrow phase
                new_contact.who = ca->owner;
                new_contact.with = cb->owner;
                world.possible_contacts.push_back(new_contact);
            }
        }
    }
}

```

you can add is_static check here as well if you want, sometimes while authoring designer will determine whether an object is static or dynamic. Static object don't have to collide with other static objects, and usually not moving. So we can skip check between statics as cheap optimization effort.

## Narrow Phase

After sorting and sweeping, we now have good sets of colliders to work on, and this is where geometry math comes in. I'm not sure if this is analytical geometry but it's quite pragmatic engineering in my opinion, or just follow the [Book](https://www.sciencedirect.com/book/monograph/9781558607323/real-time-collision-detection) as reference. Just becareful that it's quite general purpose one, you have to make sure it fits to your need.

There are probably six intersection combination you need to work on. Three shapes against three shapes. Order doesn't matter, but as function argument it does. So from six you might actually need nine function call.

1. **Sphere and Sphere**

Perhaps the fundamental above other tests, Just check such that `distance_a_to_b` < `total_radius`. For perf sake, you can just use `LengthSquared` for the comparison. Other test might rely on this.

```
IntersectionResult Geometry::Intersect(const Sphere & sphere_a, const Sphere & sphere_b) {
    IntersectionResult result = {};
    Vec3 offset = sphere_a.center - sphere_b.center;
    float dsq = offset.LengthSquared();
    float r1 = sphere_a.radius;
    float r2 = sphere_b.radius;
    float r_sum = r1 + r2;
    result.intersect = dsq < (r_sum * r_sum);
    if(result.intersect) {
        float d = std::sqrt(dsq);
        result.overlap_depth = r_sum - d;
        result.contact_normal = d > 0.0f ? offset / d : Vec3::Forward;
    }
    return result;
}

```

2. **Capsule and Capsule**

Think in terms of two vertical lines of each capsule, then find the closest point between them. You can use the general algo or just simply approximate, for example : 
```
    float dy = 0.0f;
    if(bot_cap_a.y > top_cap_b.y) {
        // a over b
        dy = bot_cap_a.y - top_cap_b.y;
    }else if(bot_cap_b.y > top_cap_a.y){
        // b over a (negative)
        dy = top_cap_a.y - bot_cap_b.y;
    }
    float dx = top_cap_a.x - top_cap_b.x;
    float dz = top_cap_a.z - top_cap_b.z;
    Vec3 v = {dx, dy, dz}; // or you do v = Closest(segment_a, segment_B)

```
Once you have establish the connection, measure the length such that it is less than total radius of the capsule. Check page 114. 
![Capsule-Capsule](../../assets/image-24.png)
  
3. **Capsule and Sphere**  
4. **Box and Box**
5. **Box** **and Sphere**

## Callback Phase

