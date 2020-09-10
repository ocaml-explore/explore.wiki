*Some notes and integration-related ideas about bringing more of the information about the OCaml Platform into the site. Most of the information is taken directly from @avsm's great talk at the OCaml Workshop (ICFP2020) which can be viewed [here](https://www.youtube.com/watch?v=E8T_4zqWmq8).*

## Problems

The site as is, is starting to get quite full of information. Parsing this as a user is becoming difficult. A good example is the number of "related workflows" that a Library Author [has to parse to find the one they want](https://ocaml-explore.netlify.app/users/library-author/). To tackle this problem I think more meta-data can be used to segment long lists of information (like [tools](https://ocaml-explore.netlify.app/platform/) or the aforementioned workflows). For example:

- Platform tools can be segmented by their lifecycle (incubate, active, sustain and deprecate)
- Workflows are trickier but there are some that could be grouped together -- documenting, publishing and releasing all fit semantically together for example. 

## Principles for Acceptance 

The OCaml Platform at this stage focuses on tools that enable and empower developers. What follows is the loose set of principles that platform tools should have, but are not strictly required. 

- Sharing: assist with the ruse and publication of OCaml code. One of the main reasons we have the OCaml Platform is to help improve the health of the ecosystem and sustain it. 
- Development: the tool should help empower an *OCaml Developer* (whether that's a beginner, experience-user, distribution manager etc.)
- Evolution: tools are likely around for years, so a tool should have a clear story for how, incrementally, it will be developed as the ecosystem evolves whilst maintaining backwards compatibility. 
- Openness: liberally licensed and no operational restrictions.

There is also a need for some evident adoption proving that a tool does indeed provide a way to tackle an existing problem. 

## Lifecycle 

Tools are classified based on at what point they are in a lifecycle. 

- **Incubation**: these are the new tools that come along to fill in some gap in the ecosystem but are not ready for release. *(odoc, ocamlformat, lsp-server, mdx, bun, dune-release)*
- **Active**: tools that are used day in and day out with strong backward compatibility. The changes will be less frequent. *(opam, opam-publish, dune, merlin, utop, ppxlib)*
- **Sustainable**: no major new features to be added here but they can be used (even if they are not being actively developed). *(ocamlfind, ocamlbuild, ocp-indent, omp)*
- **Deprecate**: time for these tools to be phased out. *(camlp4, oasis)*

## Licensing 

Different licenses for the Platform tools