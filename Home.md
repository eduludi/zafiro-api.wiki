# Zafiro API

Zafiro is an API-first Content Management System (CMS). It's a suite of four REST JSON APIs: 

* **[Content Management API](content-managment-api)**: It's the core API to allow editors to manage their contents. 
* **[Content Delivery API](content-delivery-api)**: Exposes the public contents to the world.
* **[Content Preview API](content-preview-api)**: Like Delivery API, but also displays unpublished contents to editors.
* **[Files API](files-api)**: Stores and retrieves files.

## Base Concepts
- **_Structure_**: managed by core. Site, pages, containers, etc.
- **_Contents_**: managed by extensions. Examples: news, articles, photo gallery, etc.

## Structure
Structure is based in **blocks** (as in _building blocks_). A block can have a parent and/or multiple children. 

### Blocks types

A block must have a type. Possible types:

- **Site**: block represents a website 
- **Page**: block represents a page in the website.
- **Container**: block is a content holder.

Root (_parent-less_) blocks should only be _sites_. 
_Pages_ should have as parent a site block or another page block. Pages can have subpages, or containers as children. 
Containers should only have a parent page, but not sub-containers.

### Blocks Statuses

Blocks must have one of these statuses: 

- **`Draft`**: editor started working on the content, but is not finished yet.
- **`Review`**: editor did finish working, but has no permission to publish and needs from another user to review his work (this user will publish the content)
- **`Published`**: content is public and ready to consume. 
- **`Archived`**: content is public, but marked as an old one.
- **`Deleted`**: content is in the trash can.

## Users

- Can have access to one or more points in the structure.
- If they can manage users, they can grant the same access they have to these users.
- Some users may have the ability to make content public, and others only can work on content but this content is not going to be available until it's published by someone in the first group.

## Data Model

![Zafiro data model](https://raw.githubusercontent.com/eduludi/zafiro-api/master/docs/data-model/zafiro-api.svg)