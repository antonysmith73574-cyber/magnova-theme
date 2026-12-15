# MagNova — Responsive Magazine Blogger Theme

Version 2.9 · For Blogger (Blogspot) · Light theme by default, dark mode included

MagNova is a fast magazine/news Blogger theme with a mega menu, trending ticker,
hero grid, label-based homepage blocks, sticky sidebar and full Layout
customization. No coding needed for everyday changes.

## Installation

1. Blogger Dashboard → **Theme** → dropdown arrow → **Restore** → **Upload**
2. Select `MagNova-Blogger-Theme.xml`
3. If asked about widgets, choose **Keep widgets**
4. Go to **Settings → Site feed → Allow Blog Feed = Full**
   (homepage blocks load posts from the feed; this must be Full)
5. Optional: import `demo-content-import.xml` via
   **Settings → Manage blog → Import content** to see the homepage filled.

## Homepage sections (Layout)

Every section is numbered in page order in **Layout**, so you can edit
titles, links and content with the pencil icon:

01 Top Social · 02 Desktop Header (Logo) · 03 Header Ad 728×90 ·
04 Mobile Header · 05 Main Menu · 06 Mega Menu · 07 Trending Posts ·
08 Top Feature (Hero) · 09 Travel Section · 10–16 Ad placements ·
11 Fashion Section · 12 Main Recent Posts · 13 Lifestyle + Collection ·
17 Sidebar Right · 18 Architect Section · 19 Pre-Footer Ad ·
20–22 Footer A/B/C · 23 Footer About · 24 Footer Attribution ·
25 Footer Menu · Settings: Blank Thumbnail, Related Posts,
Json Variables, Hidden Widgets

## Label blocks (how sections get posts)

Block widgets contain a short config line. The widget title is the
section heading; the config chooses which label fills it:

| Config | Meaning |
|---|---|
| `hero/Featured/5` | Hero grid from label Featured, 5 posts |
| `ticker/Trending/8` | Trending ticker from label Trending |
| `mega/Technology/5` | Mega menu posts from label Technology |
| `grid/Travel/4` | Card grid from label Travel |
| `block1/Health` | Big card + list (Fashion section) |
| `video/Lifestyle` | Video-style block from label Lifestyle |
| `4/list1/Food` | Collection list, 4 posts from label Food |
| `block2/Nature/5` | Architect block from label Nature |
| `mini/Nature/4` | Sidebar mini block |
| `recent/5` | Latest posts |
| `comments/4` | Recent comments (hides itself when there are none) |
| `3/related/default` | Related posts count on post pages |

To use your own categories, change the label name in the config and
give your posts that label. **The first label of a post is its main
category** (used for the chip and related posts).

## Posting

1. **New Post**, add a title
2. Upload a large first image (1200×800 recommended) — it becomes the
   card thumbnail and the featured image
3. Write 2–3 intro lines, insert a jump break, then the article
4. Add labels (first label = main category), e.g. `Health, Featured, Trending`
5. Publish

## Menu

Edit **05 Main Menu** in Layout (LinkList):

- Normal item: `Home` → `/`
- Mega menu item: link containing `#mega`, e.g. `Mega Menu` → `#mega`
- Dropdown child: title starts with `_`, e.g. `_About Us`
- Nested child: title starts with `__`
- Highlight button: title ends with `[highlight]`, e.g. `Download [highlight]`

## Ads

Ad widgets contain "Your Ad Code Here" placeholders. Replace the
content with your AdSense (or any) ad code in Layout. Slots: header
728×90, post header, before/after post content, related posts,
sidebar responsive, pre-footer responsive.

## Dark mode & colors

Light is the default. Visitors can toggle dark mode in the menu;
their choice is remembered. Colors, fonts and container width can be
changed in **Theme → Customize** (Theme Designer variables).

## Json Variables widget

Advanced switches in Layout → Settings · Json Variables:
`postPerPage`, `numOfPages`, `showDarkMode`, `stickyMenu`,
`stickySidebar`, `boxedMode`, `relatedCount`, `tickerSpeed`.

## Shortcodes (in post HTML view)

`[button]`, `[alert]`, `[quote]`, `[youtube]`, `[toc]`, `[ads]`, `[contact]`

## Speed notes

- Card/hero images are served right-sized and in WebP where possible
- Below-fold sections load as the visitor scrolls
- For the best PageSpeed score, upload post images to Blogger itself
  instead of hotlinking external image hosts

## FAQ

**A section is empty.** Check the label name in its config matches a
label on published posts, and Site feed is set to Full.

**Import says "not allowed".** You must be the blog admin (not just
author) to import. Check Settings → Permissions.

**Blank Thumbnail.** Fallback image for posts without an image.
Replace it in Layout if you like; do not delete it.

## License activation

After purchase you receive a license key (MN-XXXX-XXXX-XXXX).
Add it in **Layout → Settings → Json Variables**:

    var licenseKey = "MN-XXXX-XXXX-XXXX";
    var licenseCheckUrl = "https://antonysmith73574-cyber.github.io/magnova-licenses/licenses/";

One regular license covers one blog domain. If the key is missing
or the domain is not licensed, a notice bar appears on the site.
