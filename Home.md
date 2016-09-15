# Zafiro API

Zafiro is an API-first Content Management System (CMS). More than a monolithic system, its composed by a handful of [_**microservices**_](http://martinfowler.com/articles/microservices.html).

So far, it's suite of three REST APIs: 

* **[Content Management API](content-managment-api)**: It's the core API to allow editors to manage their contents. 
* **[Content Delivery API](content-delivery-api)**: Exposes the public contents to the world.
* **[Content Preview API](content-preview-api)**: Like Delivery API, but also displays unpublished contents to editors.

## Base Concepts

- **_Structure_**: managed by Zafiro's core. Site, pages, containers, etc.
- **_Contents_**: managed by Zafiro's extensions, and data stored in third-party APIs. Examples: news, articles, photo gallery, etc.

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

## Extensions

As the core only stores only website's structure, contents are managed by extensions. These extensions set up and make available third-party APIs, and their endpoints, to the system.

#### Example 

An **blog** extension registers:

* A **`ApiSource`** called `BlogAPI` with API's base url and authentication.
* Three standard REST **`Endpoints`**: `posts`, `authors` and `comments`. They represents the resources available in the `ApiSource`.

Once this has been setup, editors can choose these endpoints as data sources for their pages's containers. For example, if they want to display a list of post, they choose the endpoint `posts` and configure the block with API's parameters to get the list as they need (sort, limit, order, etc, pagination, etc).

## Data Model

![Zafiro Data Model](https://github.com/eduludi/zafiro-api/blob/master/docs/data-model/zafiro-api.png)