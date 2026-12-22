# gpt-mission-planner-schemas
Schemas for supported robotic platforms for the [GPT Mission Planner](https://github.com/ucmercedrobotics/gpt-mission-planner).

Currently supported hardware:
- [Bonsai Amiga](bonsairobotics.ai/press-release/amiga-flex/)
- [KINOVA KORTEX Gen3](https://www.kinovarobotics.com/product/gen3-robots)

## Deprecated

The schemas in [deprecated/](deprecated/) use an older mission format (`TaskTemplate`), not
BehaviorTree.CPP, so the planner does not load them and they cannot be formally verified. They are
kept for reference until they are rewritten as BehaviorTree.CPP schemas:

- [Clearpath Husky](https://clearpathrobotics.com/husky-a300-unmanned-ground-vehicle-robot/): `deprecated/clearpath_husky.xsd`
- [Boston Dynamics Spot](https://bostondynamics.com/products/spot/): `deprecated/bd_spot.xsd`
