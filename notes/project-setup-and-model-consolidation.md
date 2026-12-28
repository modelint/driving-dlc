# Project setup and model consolidation

Session notes, December 28, 2026

## Summary

This repository is now the single maintained home of the driving lane change (DLC) case study. The models were previously
spread across the `wikigen` and `xuml-populate` projects. Edit them here, not in those projects.

## Setup

- The project is attached to [driving-dlc](https://github.com/modelint/driving-dlc) and works on `main`.
- The layout follows `xuml-populate`, without the Python packaging, since this is a models-only project.
- `.gitignore` is copied from `xuml-populate`, plus `wiki/`. That folder holds a symbolic link to a local clone of the
  [wiki](https://github.com/modelint/driving-dlc/wiki).
- `working/` is ignored by git. `documentation/` is empty, so it isn't on GitHub yet.

## Where the models came from

Everything is in `input/driving`, arranged as system / domain / subsystem.

| Content | Source |
| --- | --- |
| `ego` and `road` class models, images and layouts | `wikigen`, `src/xcm_wiki/input/vehicle-guidance` |
| `ego` state models: `approach`, `dlc`, `evtrav`, `mlm`, with their diagrams and state tables | `xuml-populate`, `input/driving` |
| `system.yaml`, `ego_lane_change_elements.png` | `xuml-populate`, `input/driving` |

- `ego.xcm` was identical in both projects. `road.xcm` is 0.3.3 from `wikigen`, which adds descriptions and images to the
  0.3.2 version in `xuml-populate`.
- The `road` layouts are in `road/layouts`, while the `ego` layouts are in `ego/class-model/layouts`. Both were kept as they
  were in `wikigen`.
- No model refers to `ego_lane_change_elements.png`.

## Links to other projects

- `xuml-populate/input/driving` was replaced by a relative symbolic link to `input/driving` here. That change is local and
  uncommitted, and the link is expected to move to an untracked directory.
- `wikigen` still has its original copy, and its `CLAUDE.md` and notes still refer to it.

## Parse and populate status

| Models | `xuml-populate` | Result |
| --- | --- | --- |
| Class models only | 1.1.0 (PyPI) | Parses, does not populate |
| Class models only | `refine` branch, `4285a7e` (unreleased) | Populates |
| Class and state models, `-A` | `refine` branch, `4285a7e` (unreleased) | Fails on `evtrav.xsm` |

- 1.1.0 supports neither derived attributes nor classes imported from another subsystem. These models need both.
- The class models populate as 22 classes, 19 relationships, 2 subsystems and 3 derived attributes.
- The run stops at the first error, so it isn't known whether `approach`, `dlc` and `mlm` populate.
- The action language hasn't been tested.

## Open items

- `evtrav.xsm`, state `Set destination` (line 40): the transition goes to `Reject lane change`, which isn't defined. This is
  the error that stops the run.
- Same line: `Invalid taget lane` should probably be `Invalid target lane`, the declared event.
- `evtrav.xsm` still has intersection logic from the larger model. The states from `APPROACHING ASSUMING STOP` onward, and
  the last two transitions of `Set destination`, use undeclared events. They also refer to elements outside these class
  models, such as `R160`, `R161` and `Entrance Lane Approach`.
- `ego.xcm`: `/Inner division traversable` has a default value of `false`. `popsystem` ignores it with a warning, since the
  attribute is derived.
- Repeat the class model test against PyPI once a newer `xuml-populate` is released.
