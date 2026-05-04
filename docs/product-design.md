# My Garden Product Design

## Overview

My Garden is a mobile app for helping users record, plan, and visualize their personal gardens.

The app combines three related ideas:

- A personal plant record system
- A 2D garden layout planner
- A seasonal and location-aware garden simulation

The MVP should focus on a practical 2D experience while keeping the underlying layout model compatible with a future 3D garden view.

## Target Users

My Garden is for home gardeners who want to:

- Keep track of what they planted
- Remember plant varieties, ages, photos, and diary notes
- Understand where each plant is located
- Plan whether mature plants will fit in available space
- Add physical garden elements such as paths, chairs, fountains, and stone steps
- Preview how the garden may look or behave across seasons

## Core MVP Goals

The MVP should support:

- Creating and editing plant records
- Adding photos and diary entries for plants
- Viewing plants item by item
- Creating 2D garden areas with real-world dimensions
- Dividing garden areas into blocks or grid cells
- Capturing garden conditions such as sun, shade, moisture, wind, and surface type
- Starting from garden templates such as balcony garden, concrete garden, or backyard bed
- Placing plants on the 2D garden layout
- Showing current and mature plant footprints
- Warning when mature plant sizes overlap or do not fit
- Adding non-plant garden elements to the layout
- Supporting simple seasonal states for plants
- Storing layout data in a way that can later support 3D

## Primary App Areas

### Plants

The plant record view is the item-by-item view of the garden.

Each plant should include general information:

- Common name
- Scientific name
- Variety or cultivar
- Plant category
- Planting date
- Estimated or calculated age
- Photos
- Notes
- Diary entries
- Garden location
- Current size
- Mature size

Useful filters may include:

- Garden area
- Plant category
- Age
- Season
- Health or status
- Recently updated
- Blooming or harvest period

### Diary

The diary captures the story of each plant over time.

Diary entries may include:

- Date
- Title
- Notes
- Photos
- Tags
- Growth observations
- Bloom or harvest notes
- Pest or disease notes
- Care actions
- Weather-related observations

The app may eventually support both per-plant diaries and a combined garden-wide diary.

### Garden Layout

The garden layout is a 2D top-down planner.

The layout should support:

- Garden areas or beds
- Garden condition attributes
- Starter templates for common garden types
- Real-world dimensions
- Configurable block size
- Grid-based placement
- Plants
- Non-plant garden elements
- Current footprint overlays
- Mature footprint overlays
- Fit and overlap warnings

This view should behave like a planning tool rather than only a drawing surface.

### Garden Setup

Garden setup should help users describe the physical environment before they start placing plants.

A garden should have normal growing-condition attributes:

- Sun exposure
- Shade pattern
- Moisture level
- Drainage
- Wind exposure
- Surface type
- Soil type, if applicable
- Container or in-ground planting
- Water access
- Indoor, balcony, patio, rooftop, or yard context

These attributes should be available at both the garden level and the smaller garden area level.

For example, a whole garden may be a balcony garden, but one corner may receive afternoon sun while another is mostly shaded.

### Seasonal Simulation

The MVP seasonal simulation can be rule-based and approximate.

It should support:

- Current season
- User location or climate zone
- Plant seasonal states
- Basic visual changes in the 2D layout
- Active, blooming, dormant, harvestable, or at-risk states

Future versions can improve this with richer climate data, hardiness zones, plant databases, and more realistic visual simulation.

## Garden Grid And Space Planning

A common gardener problem is understanding whether a plant will fit after it reaches mature size.

The app should allow each garden area to be divided into small blocks. Each block represents a real-world dimension.

Example block sizes:

- 1 ft x 1 ft
- 6 in x 6 in
- 30 cm x 30 cm
- 50 cm x 50 cm
- 1 m x 1 m

For an MVP, `1 ft x 1 ft` or `30 cm x 30 cm` should be good defaults.

### Example

A rose bush may currently occupy only one block, but its mature footprint may be 3 x 3 blocks.

The layout can then show:

- Where the plant is currently located
- How much space it may take at maturity
- Whether it fits in the selected space
- Whether it overlaps another plant, path, chair, fountain, or garden object

### Fit Checks

The MVP should check:

- Whether the mature footprint fits inside the garden area
- Whether it overlaps other mature plant footprints
- Whether it overlaps non-plant elements
- Whether it blocks paths or stone steps
- Whether it violates simple spacing rules
- Whether the selected garden area conditions match the plant's basic needs

## Garden Conditions And Templates

Garden conditions describe what the growing environment is like.

These conditions can be used to:

- Help users remember the character of each area
- Suggest suitable plants
- Warn when a plant may struggle
- Improve seasonal simulation
- Make garden setup faster through templates

### Condition Attributes

The MVP should support a practical set of condition attributes.

```text
Sun exposure
- full_sun
- part_sun
- part_shade
- full_shade
```

```text
Moisture level
- dry
- moderate
- moist
- wet
```

```text
Drainage
- fast_draining
- average
- slow_draining
- waterlogged
```

```text
Wind exposure
- sheltered
- moderate
- exposed
```

```text
Surface type
- soil_bed
- raised_bed
- lawn
- concrete
- balcony
- rooftop
- deck
- gravel
```

```text
Planting mode
- in_ground
- raised_bed
- container
- mixed
```

Useful optional attributes:

- Soil type
- Soil pH
- Irrigation method
- Water access
- Frost exposure
- Heat reflection
- Privacy or enclosure
- Weight limit for balcony or rooftop gardens

### Area-Level Conditions

Garden conditions should be overridable per area.

Example:

```text
Garden
- type: balcony garden
- surface: concrete
- planting mode: container
- wind: exposed
```

```text
GardenArea
- name: left railing
- sun exposure: full sun
- moisture: dry
```

```text
GardenArea
- name: shaded corner
- sun exposure: part shade
- moisture: moderate
```

This keeps the setup simple while still letting the user model real differences inside the same garden.

### Garden Templates

Garden templates should help users start quickly.

A template can prefill:

- Garden type
- Common conditions
- Suggested block size
- Common layout elements
- Common planting mode
- Starter garden areas
- Notes or warnings

Initial MVP templates:

```text
Balcony Garden
- surface: balcony
- planting mode: container
- wind: moderate to exposed
- sun exposure: user selects
- common elements: railing, pots, planter boxes, chair
- notes: consider weight limits and wind exposure
```

```text
Concrete Garden
- surface: concrete
- planting mode: container
- drainage: fast outside containers, container-dependent for plants
- moisture: dry
- heat reflection: high
- common elements: pots, raised planters, chairs, fountain, stone steps
- notes: containers may dry quickly in warm seasons
```

```text
Backyard Flower Bed
- surface: soil_bed
- planting mode: in_ground
- drainage: average
- moisture: moderate
- common elements: path, border, trellis, bench
- notes: soil and sun can vary by area
```

```text
Raised Bed Garden
- surface: raised_bed
- planting mode: raised_bed
- drainage: fast_draining
- moisture: moderate
- common elements: raised beds, paths, trellis, irrigation
- notes: useful for vegetables, herbs, and compact flowers
```

```text
Patio Container Garden
- surface: deck or concrete
- planting mode: container
- moisture: dry to moderate
- common elements: pots, planter boxes, table, chairs
- notes: container size matters for mature plant fit
```

### Template Flow

When creating a garden, the user can:

1. Start from scratch.
2. Choose a garden template.
3. Confirm dimensions and block size.
4. Adjust sun, moisture, surface, and wind.
5. Add or edit garden areas.
6. Start placing plants and elements.

Templates should speed up setup but never lock the user into fixed choices.

## Non-Plant Garden Elements

Users should be able to place non-plant items in the garden layout.

Examples:

- Stone steps
- Paths
- Chairs
- Benches
- Tables
- Fountains
- Ponds
- Trellises
- Raised beds
- Pots and planters
- Sheds
- Lights
- Statues
- Fences
- Compost bins
- Bird baths

For MVP, these objects should:

- Appear on the 2D layout
- Have a type
- Have a name
- Have position, size, and rotation
- Optionally have notes or a photo
- Participate in overlap checks

Later, some garden elements may affect simulation. For example:

- Trellises may support climbing plants
- Fences, sheds, and pergolas may cast shade
- Fountains and ponds may affect the visual mood of the garden
- Furniture and paths may define usable walking or sitting space

## Plant-Specific Detail Templates

Plants should support optional type-specific details.

The general plant profile should remain simple, but certain plant groups need specialized fields.

### Rose Details

Common rose-specific fields:

- Rose class or breed type
- Breeder
- Year introduced
- Fragrance strength
- Bloom form
- Repeat blooming
- Thorniness
- Disease resistance
- Mature size

Example rose classes:

- Hybrid Tea
- Floribunda
- Grandiflora
- Climbing
- Shrub
- Old Garden Rose

### Clematis Details

Common clematis-specific fields:

- Pruning group
- Flowering season
- Flower size
- Climbing habit
- Support type
- Mature height
- Pruning notes

Example pruning groups:

- Group 1
- Group 2
- Group 3

### Template Strategy

Instead of hard-coding every plant type into separate database tables too early, the MVP can use flexible plant attributes.

This allows new plant-specific templates to be added over time without requiring major schema changes.

## Data Model Draft

### Garden

```text
Garden
- id
- name
- location
- climate_zone
- unit_system
- garden_type
- default_sun_exposure
- default_moisture_level
- default_drainage
- default_wind_exposure
- default_surface_type
- default_planting_mode
- water_access
- notes
- created_at
- updated_at
```

### Garden Area

```text
GardenArea
- id
- garden_id
- name
- width
- depth
- unit
- block_size
- grid_columns
- grid_rows
- shape
- sun_exposure
- moisture_level
- drainage
- wind_exposure
- surface_type
- planting_mode
- soil_type
- notes
- created_at
- updated_at
```

### Garden Template

```text
GardenTemplate
- id
- name
- description
- garden_type
- default_width
- default_depth
- default_unit
- default_block_size
- default_sun_exposure
- default_moisture_level
- default_drainage
- default_wind_exposure
- default_surface_type
- default_planting_mode
- suggested_elements
- suggested_areas
- notes
```

### Plant

```text
Plant
- id
- garden_id
- common_name
- scientific_name
- variety
- category
- planting_date
- estimated_age
- primary_photo
- status
- notes
- created_at
- updated_at
```

### Plant Attribute

```text
PlantAttribute
- id
- plant_id
- group
- key
- value
```

Examples:

```text
group: rose_details
key: breeder
value: David Austin
```

```text
group: clematis_details
key: pruning_group
value: Group 3
```

### Diary Entry

```text
DiaryEntry
- id
- plant_id
- date
- title
- text
- photos
- tags
- created_at
- updated_at
```

### Garden Element

```text
GardenElement
- id
- garden_id
- type
- name
- photo
- material
- color
- notes
- created_at
- updated_at
```

### Garden Object Placement

Plants and non-plant elements should share a common placement model.

```text
GardenObjectPlacement
- id
- garden_area_id
- object_type
- source_id
- x
- y
- width
- depth
- height
- rotation
- footprint_shape
- layer
- current_width
- current_depth
- mature_width
- mature_depth
- mature_height
- seasonal_state
```

`object_type` can be:

```text
plant
element
```

This model supports the 2D MVP and can later be interpreted by a 3D renderer.

## 2D MVP, 3D Later

The MVP should remain 2D.

It should not include:

- True 3D editing
- Camera controls
- Realistic plant rendering
- Terrain slope
- AR placement
- Complex lighting simulation

However, the data model should be 3D-ready by storing:

- Real-world width
- Real-world depth
- Height
- Rotation
- Footprint shape
- Seasonal state
- Object layer

In a future 3D view:

- `x` maps to horizontal ground-plane position
- `y` maps to ground-plane depth
- `height` maps to vertical size
- `width` and `depth` map to the object footprint
- `rotation` maps to object orientation

## Suggested MVP Navigation

The mobile app can use these main tabs:

- Garden
- Plants
- Diary
- Seasons
- Settings

### Garden Tab

The primary 2D layout planner.

### Plants Tab

The item-by-item plant list and plant profile entry point.

### Diary Tab

Recent diary entries across the whole garden.

### Seasons Tab

Seasonal preview and simple simulation.

### Settings Tab

Location, climate zone, units, backup, and other preferences.

## Open Product Questions

- Should the MVP require login, or start as local-only?
- Should plant photos be stored only locally at first?
- Should location be manually entered, automatically detected, or both?
- Should the first garden area be a rectangle only?
- What block size should be the default?
- Which garden templates should be built into the MVP?
- Should condition attributes use simple presets only, or allow custom values?
- Should sun and shade be stored as a simple attribute first, or as a time-of-day map later?
- Should the app start with built-in plant templates, or let users create all fields manually?
- How detailed should seasonal simulation be in the first version?

## First Implementation Milestone

The first milestone should prove the main product loop:

1. Create a garden.
2. Choose a garden template or start from scratch.
3. Create one garden area with dimensions, block size, and growing conditions.
4. Add plant records.
5. Place plants on the 2D grid.
6. Show mature plant footprint.
7. Add one or more non-plant elements.
8. Detect obvious layout and condition conflicts.
9. Add diary entries to plants.
