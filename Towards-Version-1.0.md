This page seeks to layout the roadmap towards a version 1.0 of the Explore OCaml site. 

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



