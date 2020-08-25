This page seeks to layout the roadmap towards a version 1.0 of the Explore OCaml site. The TL;DR is the site is in good shape now but could benefit from stronger assertions on collection data structures, better tooling for users to create workflows and ultimately (though perhaps not for V1.0) greater automation of tasks (are workflows up to date, new versions of the platform tools etc.)

## Principles 

This 1.0 version of Explore OCaml has the following principles: 

 - The site should be updated regularly in order to be useful. 
 - The site should be accessible.
 - The site should be self-hosted and automate as many tasks as possible easing its maintainability.

These principles ensure the site it useful, maintainable, accessible and in the long-term sustainable.  

## Content Goals  

Content goals explain what information the site aims to give to end users. It's important to establish well-bounded content goals in order to give the site focus and for it to eventually reach a state of completion. The site revolves around workflows, platform tools and users. 

 - Users: a good overview of a broad selection of the OCaml community users with good representation. In the long-term it would also be good to invite specific users to either contribute or provide useful insight into solutions and pain-points of being user `X` in the OCaml ecosystem. 
 - Platform: the OCaml Platform, for many, is still a bit of a mythical beast. I propose that Explore OCaml become a central point of information for the OCaml Platform with breakdowns of the individual tools linking to the workflows they help produce. 
 - Community Libraries: OCaml packages that are not part of the platform but have become de facto standards in doing certain tasks. 
 - Workflows: the largest section of the site and probably the one that needs updated the most frequently, the workflows are defined next in their own section. 

## Workflows 

A workflow is a recommended way of getting something done in the OCaml ecosystem. A workflow must have: 

1. `1..*` users 
2. `0..*` platform tools 
3. `0..*` community libraries 

A workflow should be formulated as an action such as "Adding unit tests to your OCaml library". These should be generic where they can be and likely won't contain a specific tool or library in the title.

Workflows have a strong-focus on getting things done. The idea being by the time someone finishes reading a workflow they're mostly prepared to do it themselves. This means including build information (dune files), providing minimal examples, although they should be realistic and contain useful, real-world information. For example consider using `Ppxlib.metaquot` -- telling users about `[%expr fun x -> x]` is good but doesn't place it in a real-world context where it is useful. Making the link between the existence of a feature of a tool or platform and a use-case should be explicit. 

> Should versioning of tools and libraries be a feature of a workflow page, should it incorporate this meta-data?



### Maintenance 

Bit-rot is a thing. In order for the workflows and examples to maintain up to date most code examples should be built in an examples folder or be snippets for `mdx` to evaluate. One problems is versioning -- I think that the Explore repo explicitly depending on versions of different tools works i.e. a big `explore.opam` file. Maybe duniverse vendoring could work here à la (I think) RWO.

> How to handle versioning -- should explore contain all the dependencies for the example repos? Should they be vendored?

In terms of additional content or prior reading, workflows should provide links to good resources where prior reading is a must. A small introduction and refresher would be ideal with links to more if readers are curious. The PPX workflow is a good example where knowledge of the OCaml `Parsetree` is absolutely necessary so it contains a quick starter on that before pointing to more resources, the compiler etc. 

## Platform

The platform represents the basic ingredients for many workflows and OCaml projects in general. Explore OCaml can give detailed information about each of them and act as a centralised source for answering questions like "What is the OCaml Platform" and "What is the future of the OCaml Platform". It can also integrate meta-information like licensing, current version etc.

> This might suffer from the same problems of maintenance. Maybe, in the future, this could be automated though opam/github api?

## Implementation Details 

Workflows, users, libraries and tools are all collections. They share many similar concepts like relations between collections, producing an HTML page etc. but at the same time they have differing frontmatter. This should be, in a sense, type-checked. The `explore build` command should be able to give good errors for when a collection (described in markdown) in malformed. Here is what I envisage: 

```markdown
---
title: Adding Unit tests to your Project
date: 2020-08-05 09:10:42
authors:
  - Patrick Ferris
description: Write tests to check the functionality of your code using Alcotest
tools:
  - Dune
libraries:
  - Alcotest
---
Content...
```

This would then be described by the following OCaml type and maybe using [`ppx_deriving_yaml`](https://github.com/patricoferris/ppx_deriving_yaml) we can get `of_yaml` functions. 

```ocaml
type workflow = {
  title: string;
  date: string;
  authors: string list; 
  description: string; 
  tools: string list;
  libraries: string list;
  body: string 
} [@@deriving yaml]
```

When reading files using `Jekyll_format` the `of_yaml` function can be used to create these types and can raise errors if it returns ``Error (`Msg ...)``. This means we can catch at build-time malformed collection entries and also makes accessing/manipulating collection data easier. 

### Describing Relations 

As previously mentioned, workflows are the corner stone of the site having users, libraries and tools related to them. However, the actual `(workflow, user)` relation is specified in the `user`. This adds some overhead to creating a new workflow i.e. you will have to modify multiple users to relate the workflow to them, but this allows the added benefit that we can impose an ordering on the workflows on a per-user basis. 

The relations are described by `string list`s -- all collections items **must have a title** as this is what is used for building the relation. Concretely, if the title is `Adding unit tests` then in a given user I should have: 

```
workflows: 
  - Adding unit tests
```

This is a little brittle, but `explore build` could give some useful errors when no matches are found. 

## Make Content Adding Easy

One large goal is to make adding content easy. The original plan, and currently still a working feature, is using Netlify CMS. This allows users to access a portal which describes the layout of a given collection item helping prevent the malformation problem. It would also mean no coding would be required, you don't even need to know how git works. 

Unfortunately, with using MDX and specifying the workflows relation in a separate user this makes the Netlify CMS solution not as viable (you can't check code or edit multiple files in a single PR). A halfway house solution is to provide more tools from the Explore CLI to make writing the workflows easier, for example here are some nice ideas: 

```
explore new <workflow|user|...> : adds a new complete template for any collection with pre-filled frontmatter.
explore time : prints the time format of `now` to the terminal (maybe specify file to update time automatically?)
explore lint <type> <file> : instead of failing at build-time, you could explicitly lint a given collection item specifying the type of collection it is.  
```

## Collection Schema

What follows are proposed schemas for the collections presented as OCaml types. Note, any `'a list` are inherently optional so the implementation should treat missing properties that would otherwise generate a list as being `[]`.

### Workflow 

```ocaml
type workflow = {
  title: string;
  date: string;
  authors: string list; 
  description: string; 
  tools: string list;
  libraries: string list;
  resources: resource list 
  body: string 
} and resource = {
  title: string;
  description: string;
  url: string option; 
}
```

A resource is an external source of information. 

### User 

```ocaml
type user = {
  title: string;
  date: string;
  description: string; 
  workflows: string list; 
  body: string 
}
```

### Platform Tool

```
type tool = {
  title: string;
  repo: Uri.t;
  license: license;
  latest_version: int * int * int 
  date: string;
  description: string; 
  body: string 
} and license = [`MIT of string | ...] 
```

The license field can contain links to more information about that particular license. 

### Library 

```
type tool = {
  title: string;
  repo: Uri.t;
  license: license;
  latest_version: int * int * int 
  date: string;
  description: string; 
  body: string 
} and license = [`MIT of string | ...] 
```

## Moonshot Ideas 🌙

What follows are some ideas for future iterations of explore. 

 - Self-host the site say on a MirageOS Unikernel. This would (1) be very cool and offer a nice, non-trivial example of using Mirage (always a win) and (2) open the doors to lots of possibilities and flexibility from a "backend" point-of-view including: 
    + Use Irmin + Git to synchronise content and rebuild using Github Actions.
    + Periodically inspect updated times of workflows, if a certain amount of time has elapsed email someone or automatically create github issues 🚀 
    + Similar to the last one, if we include versions of libraries we could periodically check opam for the latest and report when say a major version change takes place.  
 - Build-time accessibility checker. There is already a small check over the Omd AST that headings are "well-nested" (helps access and for the ToC) but there are **many** more checks that could be done especially over the Tyxml.HTML AST before printing the documents to file. Things like: 
    + `alt` tags for images
    + `roles` for elements which are navigable say a `div` with a `tabindex`. 
    + Warnings/User-advice mode for suggesting non-checkable things like: if there is an embedded video, does it have good captions? 

