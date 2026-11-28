# FEP-0016 Sheet Design: a core workbench for folded sheet parts

| FEP-0016       |                                                                                    |
| -------------- | ---------------------------------------------------------------------------------- |
| Type           | Core Change                                                                        |
| Status         | Draft                                                                              |
| Author(s)      | sliptonic                                                                          |
| Version        | 0.1                                                                                |
| Created        | 2026-11-26                                                                         |
| Updated        | 2026-11-28                                                                         |
| Discussion     | [FreeCAD #31913](https://github.com/FreeCAD/FreeCAD/issues/31913)                  |
| Implementation | https://github.com/sliptonic/FreeCAD/tree/sheetmetal-poc                        |

I propose a new core workbench, **Sheet Design**, for parts that are made from a flat sheet by cutting and folding. It covers sheet metal and it covers packaging. A working prototype exists.

## Motivation

Sheet metal is a standard part of every commercial CAD package. FreeCAD only has it as an addon. A new user doesn't find it, core workbenches can't depend on it, and it isn't part of our review, test, or release process.

The SheetMetal addon has carried this for ten years and a lot of people depend on it. I'm not proposing to throw that away. But when we discussed moving it into main (#31913) we closed the issue without merging, and I think that was the right call. The addon has no model of the sheet. Every feature takes a solid and works out again what sheet it represents. That makes the flat pattern a separate object that the user has to update, and it makes every feature slower as the part grows. Those aren't bugs that more work on the addon will fix. They follow from how it is built.

That discussion ended with two asks: write a FEP, and decide between improving the addon and starting fresh the way Assembly did. This is the FEP, and I'm proposing we start fresh. I didn't want to bring a proposal without something that runs, so I built it first.

## Rationale

**Keep a model of the sheet.** The part is a set of flat panels joined by bends. The folded solid and the flat pattern are both generated from that model, so they can't disagree and there is no unfold step to fail. Almost everything else in the proposal follows from this one decision. On a test part with 420 holes, adding a flange takes 0.2 s where the addon takes 1 to 2 s, and the flat pattern takes 0.05 s instead of 5.5 s. Most of that comes from the model, not from C++.

**It isn't only sheet metal.** Once the model existed, I tried it on something else: the standard corrugated box styles in the Fibre Box Handbook. A box is a sheet with cuts and folds. 53 of the 56 styles fold correctly from their blanks with no change to the kernel. That's the reason for the name. "Sheet Metal" would describe one of the industries this serves, and the name would also collide with the addon, which needs to stay installable alongside.

**Use what FreeCAD already has.** I don't want a workbench that is an island. Features are PartDesign features and live in a Body. Input comes from sketches. Bend data comes from the Material system. Drawings are TechDraw pages. Where FreeCAD already has an answer, Sheet Design uses it and adds only what is specific to a folded sheet.

**Follow what users already know.** Where SolidWorks has a name or a convention for something, we use it, unless FreeCAD's own guidelines (FEP-0007) say otherwise. People arriving from other tools shouldn't have to relearn vocabulary.

## Specification

These are the rules that shape the whole workbench. Individual features follow from them and are described in the documentation, not here.

1. **One explicit sheet model per part,** implemented in C++ with no GUI dependency. Every feature edits the model. Nothing reverse engineers a solid, except the two commands whose job is to import one.
2. **The flat pattern is an output, not a command.** It updates with the part on recompute. A feature can be applied in the flat state as well as the folded state.
3. **Three ways in, one model.** Build from a panel and flanges, fold a flat blank, or read an existing solid. After that the same features apply to all three.
4. **Sheet values are not per feature.** Thickness and bend radius live in one Sheet Rule object that the part finds through the document tree. K-factor and shop bend tables can come from the material assigned to the Body.
5. **Collisions are measured.** Every feature reports the volume of material that occupies the same space, so an impossible part is visible instead of silently wrong.
6. **One vocabulary.** A glossary in the module (an ADR) defines each term once. "Bend" is the thing, "fold" is the action. Each industry's own words are recorded as synonyms.
7. **Commands and task panels are Python,** loaded from `.ui` files. The kernel is C++.

### Impact on existing features / subsystems

A new module, `src/Mod/SheetDesign`. It depends on Part, PartDesign, Sketcher, and Material.

The only change outside the module is two new model files in the Material module, next to the Machinability model that CAM uses. They hold bend data. That needs agreement from the Material maintainers.

### Backwards Compatibility

Nothing existing changes. The addon keeps working and both can be installed together. Addon documents are not converted, but the solid of an addon part can be read into a Sheet Design part.

## Open Issues

- Who maintains this besides me? A core module needs more than one maintainer.
- Does the addon's maintainer want to be involved, and on what terms? I'd like that.
- Material models: do they belong in the Material module as proposed?

## Alternatives

**Move the addon into main as it is.** Already discussed and closed. Core would inherit the design limit and a module with almost no tests.

**Improve the addon first, then move it.** The limits come from not having a model. Adding one is a rewrite, and a rewrite inside an addon that can't use C++ is the worst place to do it.

## Implementation

The prototype is on the branch linked above. It builds with FreeCAD and has 232 automated tests, including one that folds all 56 box styles.

It has 17 commands and covers what I'd consider the minimum for a core workbench. The documentation (see References) lists them, and is partly generated from the workbench itself. There is also a short video of it in use.

Where it is behind: it has had no real users, it has only been built on Linux, the tests aren't in CI, and there are no translations. The addon has ten years of use behind it. I'd close that gap by what users ask for, not by copying the addon feature for feature.

I'm willing to do the work to get it merged and to maintain it.

## Further Work

- Bends that aren't straight (cones, lofted transitions).
- Parts made from several pieces that lock together.
- A flat pattern as a direct input to a CAM job.

## References

- FreeCAD issue #31913, "SheetMetal: Move the external workbench in main"
- SheetMetal addon: https://github.com/shaise/FreeCAD_SheetMetal
- FEP-0007, Consistent language
- Fibre Box Handbook, box styles chapter
- Sheet Design documentation: https://sliptonic.github.io/SheetDesign_DOC/
- Sheet Design demonstration video: https://youtu.be/J7YeQ50pC-Y

## License / Copyright

All FEPs are explicitly [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
