## Platforms
- Platforms should use a list instead of a dictionary for required resources to build
- When a platform is damaged beyond x hp, it should:
    -- randomly add some of its construction resources back into the required resources list
    -- reduce effectiveness of the platform
- Platforms should be queryable using platformId (perhaps using platform/resource manager)

## Units
- Complete redesign suggested, using a unit manager as the "smart" part and having the actual
units be dumb objects (see UML)

![UML Diagram for improved unit idea](https://i.imgur.com/TkiMfEw.png)

