# Migrate powsybl-core version to v4.1.0

In this release, powsybl-core version has been updated from version 4.0.0 to 4.1.0. This does not create any migration issue with powsybl-line-diagram, but if you are also using powsybl-core directly, please refer to [powsybl-core migration guide](https://github.com/powsybl/powsybl-core/wiki/Migration-guide-v4.1.0) to fix any issue due to that migration.


# Graph refactoring
The [PR #207](https://github.com/powsybl/powsybl-single-line-diagram/pull/207), which allows to draw lines internal to a substation, introduced several breaking changes:
- `Graph` is renamed to `VoltageLevelGraph`
- `Graph` is now an interface whose subclasses are `VoltageLevelGraph`, `SubstationGraph` and `ZoneGraph`
- To share snakelines management, `AbstractBranchEdge` and `AbstractLayout` classes have been added :
![](https://user-images.githubusercontent.com/63394973/114214694-f28c6a80-9964-11eb-8bec-85f96bf9c2bc.png)![](https://user-images.githubusercontent.com/63394973/114217356-549a9f00-9968-11eb-9d80-11dba6fa624a.png)