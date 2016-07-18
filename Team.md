> [Wiki](Home) ▸ Team

Example subpages could be as below:

* [Joining resin.io](Joining)
  * Basic Tool Setup & Tips
* [Taking leave](Leave)
* [Friday hacks](Friday Hacks)

This would be accomplised by adding navigation breadcrubst to the top of each page, e.g. for "Joining" above:

```
> [Wiki](Home) ▸ [Team](Team) ▸ Joining
```

* * *

Alternatively, could be a long page with table of contents.

This would be accomplised by adding anchors to the headers, and linking there from the table of contents:

```
1. <a href="#header">Header</a>

## Header
```

The anchor link is created by Github automatically:

* cast to lowercase
* space replaced by `-`
* special characters are removed

## Contents

1. <a href="#joining">Joining</a>
  1. <a href="#basic-tool-setup--tips">Basick Tool Setup & Tips</a>
1. <a href="#taking-leave">Taking Leave</a>
1. <a href="#friday-hacks">Friday Hacks</a>

## Joining

### Basic Tool Setup & Tips

## Taking Leave

## Friday Hacks
