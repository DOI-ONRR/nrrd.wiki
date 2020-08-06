This styleguide contains design documentation and components for the Natural Resources Revenue Data website (https://revenuedata.doi.gov/). Here you’ll find the design building blocks of the site, from basics like typography and colors to more intricate components like javascript-generated charts and maps. This guide assumes knowledge of html, css, and other technologies used to build this website.

## Goals of this styleguide
* Give insight into the why behind our style decisions
* Promote consistency
* Make it easier to maintain and add new content
* Show how some types of content can be laid out

## Design principles for the NRRD site
### Let the data speak for itself
Keep graphs free from superfluous embellishment and decorative “chart junk.” Tasteful, minimal illustrations may be used where appropriate, to help make the site more friendly. Infographics here and there can serve to visually explain some concepts and systems. Most of the site’s visuals are in the form of data-driven charts, in keeping with its goals.

### Offer depth as-needed
Provide complete documentation and intuitive access to full data sets, but don’t overwhelm users by presenting all levels of data at the same time.

### Surface what’s interesting
People want to see the latest information, so always show the most recent data by default. Also, big numbers and dramatic trends often lead to meaningful stories, so choose scannable chart designs that make trends legible without making users poke around to root them out.

### Cater to both experts and novices
The site is meant to serve a wide range of users, ranging from experts who know the industry well to interested citizens who are brand new to the concept of extraction on public lands. Experts want all the data, fast, so give them easy access to downloads, and look to build powerful tools that let them customize the information. Less-experienced visitors need more guidance and background information. Work to meet their needs without dumbing down the site, or impacting the experience for those who rely on this information as part of their job.

### Make it work on their device
It’s a challenge to design complex data-heavy content for mobile. Everyone uses a smartphone, though, so do the design work necessary to make everything responsive. For example, collapse longer content into accordions, or disable map hover behavior on mobile in favor of state selectors.

### Make it accessible
We also adhere to accessibility guidelines laid down in [Section 508](https://accessibility.18f.gov/checklist/), so those with impaired vision can access all of the information on the site in some way.

## Styles
### Colors
#### Primary palette
$black-light #323c42
$green #587f4c
$blue #1478a6
$gray-pale #f0f6fa
$white #ffffff
$gray-darker #5c737f
$green-light #cde3c3
$gray-light #d3dfe6

#### Supporting palette
$black #1c2326
gray-darkest #435159
$gray-dark #768d99
$gray #a7bcc7
$gray-lighter #ebf3f7
$green-dark #2f4d26 
$green-state-hex #46653c
$green-land #69995a
$green-mid #9dbd92
$blue-dark #086996
$blue-mid-dark #3d95bd
$blue-mid #79bbda
$blue-cthru rgba(198, 233, 255, 0.93)
$blue-light #dcf4fd

The supporting color palette is composed of lightest and darkest variations of the primary color palette. A broad supporting color palette adds nuance and depth to illustrations, data visualizations, and complex components.

#### How colors are used
##### Blacks and grays
Cool grays are used widely in the site, predominantly for large background fills.

$black: h1, h3, and h4 header text
$gray-darkest: h5 header text
$gray-dark: the text on disabled buttons
$gray: maps, as rules with custom headline styles on Revenue pages
$gray-lighter: primarily in flowcharts, and as an option for large background containers

##### Greens
Green represents land-ownership in maps, and data in charts. It also serves to add a bit of color to the site here and there, and helps make hierarchy more distinct when used as a rule with some headers.

$green-dark: complex bar charts
$green-state-hex: for maps only
$green-land: for maps only
$green-mid: for maps only

##### Blues
Blues do not feature heavily in the site design. They’re mainly reserved for links, buttons, and the county-level maps on state Explore pages.

$blue-dark: the text color over the $blue-cthru background color (on the filter panel for Federal Revenue by Company), to achieve sufficient color contrast
$blue-mid-dark: for maps only
$blue-mid: for maps only
$blue-cthru is semi-transparent, and used as the background color for filter panel overlays
$blue-light: for maps only

## Icons
Many of the site’s icons are from different contributors on [The Noun Project](https://thenounproject.com/), and are used under a Creative Commons license with attribution in the humans.txt file. Others are designed from scratch.

Even though they are from different sets and artists, they share common style attributes. When picking or building new icons, make sure to match these characteristics:

* highly rounded corners
* default style uses heavy outlines, unfilled solid interior spaces
* if shapes overlap in space, lines leave a gap where they meet instead of intersecting (.icon-cloud, .icon-wind, .icon-coal, .icon-copper )

### Creating new icons
For finding or building new icons in the future, the following resources match icon characteristics used on the NRRD site. Each example is from an open source icon set, but specific licenses differ for each. After you’ve picked a new icon, be sure to add citations for it to humans.txt

* Font Awesome, [regular style, free collection](https://fontawesome.com/icons?d=gallery&s=regular&m=free).
  * Select an ]individual icon](https://fontawesome.com/icons/address-book?style=regular) to download it as an SVG
  * [License](https://fontawesome.com/license?from=io)
* The [Consumer Financial Protection Bureau’s icons](https://thenounproject.com/cfpb_minicons/uploads/) on the Noun Project
* [Feather icons](https://feathericons.com/)
  * [MIT License](https://github.com/feathericons/feather/blob/master/LICENSE)
  * [GitHub repository](https://github.com/feathericons/feather)

## Typography
### Typeface
[Lato](https://fonts.google.com/specimen/Lato?selection.family=Lato) is used for all headers and text on the site. Lato was chosen for the following features:

* it uses tabular figures, which are ideal for tables and numerical data
* stylistically it’s an unassuming font which doesn’t try to assert too much personality, and remains neutral
* it offers a good range of weights
* fast loading times

### Weights
Three weights of Lato are used on the site: Light (300), Bold (600), and Book (400).

Light is the base weight, the default. Book is an in-between weight used for sticky side navigation, all-caps chart titles, and other occasions where bold would be a little too overpowering.

### Links
We use a variety of link styles depending on function and context. We use at least two visual characteristics in combination to denote links (e.g., color and underline or color and heavier weight).

#### Side navigation and some data and documentation links
* links with relatively heavy font weight (400)
* underline on hover

#### In-sentence links
* underlined until hover
* comprises the majority of links on the site

#### “Call-to-action” links for data, documentation, and downloads
* relatively heavy font weight (400)
* proceeded by an icon

#### External sites, typically data providers
* relatively heavy font weight
* trailing arrow

#### Glossary
These aren’t technically links, but rather span elements that toggle an interactive glossary

* dotted underline style with book icons