---
title: "Collision System : Pt 2"
description: Intersections test between shapes
pubDate: 2026-11-30
draft: true
comments: true
---
This should be the final part for collision system, and it already took me two weeks to grasp not only how to intersections between shapes works, but to cull, visualize and giving it a feedback behavior (collision callback). It's quite challenging as you're dealing with 3D space, the technique you learn in books usually had to be modified to calculate the extra dimension.

## Flow & Structure Recap

Let's recap how I structured the collision system around the engine. Last week is about collider registration, inside the cullpass where it fits most. The goal of the registration is simply pushing object who has active collision unto the isolated *collision world* (*physics world*). Now it's about making those collider tested against each other, and It's going to be on It's own collision pass. 

![Collision System Passes](../../assets/image-22.png)

First before reaching any shape tests we need to *cull* or optimize those registered colliders to find potential collisions, It's *Broad Phase* job to determine that. Most standard way to do it is via "Sort and Sweep" or "Sweep and Prune", most books prefer the former term.

![Real Time Collision Detection By Christer Ericson p.337](../../assets/image-23.png)

The core intuition of the algorithm is to analyze the bouding box of each collider by sorting, project the vertex and compare them in 2D plane. Yes It's not the bounding of the mesh, but the bounding of the collider, so you'll need extra helper to calculate that. This technique is based on [Separating Axis Theorem](https://en.wikipedia.org/wiki/Hyperplane_separation_theorem), if I may paraphrase in my own terms : *If you have set of closed shapes, then there is a separating line/plane between them with gap, then the line orthogonal to that separating line/plane is called **separating axis.*** As programmer we're interested in this separating axis line to ***sort*** part of the `SortAndSweep`. But in my game, I can just test on just one axis which was the Z axis, otherwise if you follow the book there will be extra algorithm just to pick which axis to choose by variance (how spready it is).

Full Code : 
```
// Sort axis chosen manually (Z axis)
void CollisionWorld::SortAndSweep() {
    // NOTE: Real-Time Collision Detection By Christer Ericson p.337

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
                new_contact.is_coliding = false; // tested on narrow phase
                new_contact.who = ca->owner;
                new_contact.with = cb->owner;
                world.possible_contacts.push_back(new_contact);
            }
        }
    }
}

```

