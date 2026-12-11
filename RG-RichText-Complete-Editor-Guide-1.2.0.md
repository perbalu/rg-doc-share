# RG Rich Text Tools — Complete Editor and Maintenance Guide

**Rentes Genevoises · English edition · Module version 1.2.0**  
**Updated:** 2 December 2026  
**Audience:** content editors, marketers, designers and developers

This is the consolidated reference for the features introduced in versions **1.0.0, 1.1.0 and 1.2.0**. Read this one guide when working with version 1.2.0; you do not need to combine the three earlier documents.

The main guide explains how to write and format content. The maintenance appendix explains installation, full-width templates, version changes and technical checks. Examples use English content for clarity; the same markers work with French and other languages.

**All sizes in examples are illustrative, not approved Figma values.** Use the width, typography and spacing agreed for the page or component. Prefer rem values in this project.

## Contents

1. [Quick start](#1-quick-start)
2. [Where these tools work](#2-where-these-tools-work)
3. [Essential writing rules](#3-essential-writing-rules)
4. [Format words and sentences: text](#4-format-words-and-sentences-text)
5. [Group content: block](#5-group-content-block)
6. [Control content width](#6-control-content-width)
7. [Alignment, padding and margins](#7-alignment-padding-and-margins)
8. [Square blue bulleted lists](#8-square-blue-bulleted-lists)
9. [Blue quotes](#9-blue-quotes)
10. [Extra vertical space](#10-extra-vertical-space)
11. [Links](#11-links)
12. [Mobile settings](#12-mobile-settings)
13. [Complete color palette](#13-complete-color-palette)
14. [Practical recipes](#14-practical-recipes)
15. [Troubleshooting](#15-troubleshooting)
16. [Before publishing](#16-before-publishing)
17. [Maintenance appendix](#17-maintenance-appendix)
18. [Version history and source reference](#18-version-history-and-source-reference)

## 1. Quick start

Write your content with Webflow's normal Rich Text editor. Continue using its native tools for headings, paragraphs, bold, italic, links, images, bulleted lists, numbered lists and Block Quotes.

Use a marker only when you need one of the additional features below.

| What you want | Tool to use |
| --- | --- |
| A heading, bold text, italic text, link, image or standard list | Webflow's normal Rich Text tools |
| A different registered color or font size for selected words | `[[text …]]words[[/text]]` |
| Alignment, spacing or a width limit around a group of content | `[[block …]]` and `[[/block]]` in separate paragraphs |
| Square RG-blue bullets | A real bulleted list inside `[[block list="square"]]` |
| A blue quote with a pale-blue left border | A real Block Quote inside `[[block quote="blue"]]` |
| A separate extra vertical gap | `[[space height="2rem"]]` in its own paragraph |
| A full-width FAQ or Testimonial between text groups | A prepared full-width Rich Text host; insert the real component outside the text blocks |

For your first width-limited group:

1. Create a normal paragraph containing only `[[block max-width="60rem"]]`.
2. Press **Enter**, then write the content in one or more normal paragraphs or native headings.
3. After the content, create another normal paragraph containing only `[[/block]]`.
4. Save the content. Publish to staging, or ask the person responsible for publishing to do so.
5. Check the published page outside the editing interface.

The markers remain visible while editing. On a working published page, the valid opening and closing markers disappear and their formatting is applied.

## 2. Where these tools work

The processor targets native Webflow **Rich Text elements**, identified technically by `.w-richtext`. These can contain CMS content, editable Rich Text component properties or content entered directly in a page's Rich Text element.

| Location | Expected behavior |
| --- | --- |
| CMS Rich Text field connected to a Rich Text element | Supported |
| Rich Text component property rendered as a native Rich Text element | Supported |
| A standalone native Rich Text element | Supported |
| Plain Text field, ordinary Text Block or plain-text component property | Markers are not processed there |
| Native inline code or a code block | Markers remain literal as code examples |
| Designer editing canvas or an active editing interface | Markers remain visible; use the published page to judge the result |
| Preview | Requires custom code to be enabled and the module to run outside editing mode |

Use the site's prepared Text Section or Rich Text components whenever available. Their typography and responsive styles remain the starting point.

Editors do not need to add classes or change the Style panel to use these markers. A designer can apply the existing `text-rich-text` class to an appropriate new Rich Text element when setting up a page.

The processor changes the displayed page. It does **not** rewrite the stored CMS content or save generated formatting back into the editor.

## 3. Essential writing rules

### 3.1 Marker spelling

Use lowercase marker and setting names, with double quotes around values:

~~~text
[[text color="rg" size="1.25rem"]]Important information[[/text]]
~~~

Use the setting exactly as documented:

- Correct: `max-width`.
- Incorrect: `max-with`, `maxWidth` or `width`.
- Correct: `size-mobile="1rem"`.
- Incorrect: `size-tablet` or `color-mobile`.

Straight double quotes are recommended. The processor also recognizes copied typographic double quotes. Single quotes are not supported for marker values.

Do not add backslashes before the quotes. Type `max-width="60rem"`, not `max-width=\"60rem\"`.

### 3.2 Enter and Shift+Enter are different

**Block markers must be separate paragraphs, not separate visual lines within one paragraph.**

| Keyboard action | What it creates | Use for a block-marker boundary? |
| --- | --- | --- |
| **Enter** in a normal paragraph | A new paragraph | Yes |
| **Shift+Enter** | A line break inside the same paragraph | No |

Correct structure:

~~~text
[[block max-width="60rem"]]

The content is in its own paragraph.

[[/block]]
~~~

The example shows the separation between paragraphs. It does not require adding extra empty paragraphs.

An opening marker, the content and the closing marker separated only by Shift+Enter still form one paragraph. That is not a valid block, and the marker text remains visible.

The same standalone-paragraph rule applies to `[[space …]]`.

### 3.3 Keep the marker paragraphs normal

For `block` and `space`:

- Keep each marker in a normal paragraph.
- Put only the marker in that paragraph.
- Do not turn the marker paragraph into a heading, Block Quote, list item or code block.
- Keep the opening and closing block paragraphs at the same structural level in the same Rich Text element.

For `text`:

- Keep the opening and closing markers within the same paragraph, heading, list item, quote text or caption.
- A soft line break within that same text element is supported.
- Do not start the range in one paragraph and close it in another.

### 3.4 Nesting rules

| Combination | Supported? |
| --- | --- |
| A `text` range inside a `block` | Yes |
| Several consecutive `text` ranges | Yes |
| Several consecutive `block` groups | Yes |
| One `text` range inside another `text` range | No |
| One `block` marker pair inside another `block` marker pair | No |
| Native nested bulleted lists inside one `block` | Yes |

Combine the settings you need on **one opening marker** instead of nesting marker pairs.

### 3.5 Units and values

Prefer rem values. The supported length formats are:

| Format | Example | Notes |
| --- | --- | --- |
| rem | `1.25rem` | Preferred in this project; scales with the root font size |
| px | `20px` | Supported for compatibility |
| Unitless zero | `0` | Supported |
| `none` | `max-width="none"` | Supported only for maximum-width settings |

Use a period for decimals: `1.25rem`.

Negative lengths, percentages, `em`, `vw`, `vh`, `auto`, `calc()` and arbitrary CSS are not accepted as marker length values. A nonzero number without a unit is invalid.

If the root font size is 16px, `1rem` equals 16px, `1.25rem` equals 20px and `60rem` equals 960px. The actual conversion follows the site's root font size.

### 3.6 Copying examples

Copy the marker text as plain text, then use the native Rich Text tools to format the actual content.

Pasting an example from a Markdown code fence may preserve a code-block format or turn visual line breaks into soft breaks. After pasting, check that block-marker boundaries are real paragraphs.

Text such as “insert the component here” or “apply heading formatting here” is an instruction in this guide, not a special command understood by the processor.

## 4. Format words and sentences: text

Use `text` for a word, phrase or sentence within one text element.

### Basic example

~~~text
Your personal information remains [[text color="rg"]]confidential[[/text]].
~~~

Only “confidential” receives the selected color.

### Supported text settings

| Setting | Accepted value | Example |
| --- | --- | --- |
| `color` | A registered palette name or a registered six-digit HEX code | `color="rg"` |
| `size` | Non-negative rem or px length, or `0` | `size="1.25rem"` |
| `size-mobile` | The same length formats, at 767 CSS pixels and below | `size-mobile="1rem"` |
| `underline` | `true` or `false` | `underline="true"` |

Combine settings in one opening marker:

~~~text
[[text color="rg" size="1.25rem" size-mobile="1rem" underline="true"]]Important information[[/text]]
~~~

### What is retained

Use native bold, italic and links normally inside the range. Their formatting and link destinations are retained.

A size setting changes the visual font size. It does not turn a paragraph into a semantic heading. Create headings with Webflow's heading tool.

### Underline behavior

- `underline="true"` adds an underline to the selected words.
- `underline="false"` adds no extra underline.
- It does not remove an underline supplied by a link, an ancestor or the site's existing design.

### Common invalid example

~~~text
[[text color="rg"]]

This starts in a new paragraph.

[[/text]]
~~~

This is not a valid inline range. Use `block` for a group of paragraphs, or put a complete `text` pair inside each paragraph.

## 5. Group content: block

Use `block` around one or more native headings, paragraphs, lists, quotes or images.

~~~text
[[block align="center" padding="1rem 1.5rem" margin-bottom="2rem"]]

Your heading or first paragraph.

Your second paragraph.

[[/block]]
~~~

The opening marker is one normal paragraph. The closing marker is a separate normal paragraph after the content.

### Complete block setting reference

| Setting | Purpose | Accepted values / example |
| --- | --- | --- |
| `align` | Text alignment | `left`, `center`, `right` |
| `align-mobile` | Mobile text alignment | `left`, `center`, `right` |
| `max-width` | Maximum block width | Rem, px, `0` or `none` |
| `max-width-mobile` | Mobile maximum block width | Rem, px, `0` or `none` |
| `margin` | Outer spacing on all sides, or vertical/horizontal spacing | `margin="1rem"` or `margin="1rem 2rem"` |
| `margin-mobile` | Mobile outer spacing | Same one- or two-value format |
| `padding` | Inner spacing on all sides, or vertical/horizontal spacing | `padding="1rem"` or `padding="1rem 2rem"` |
| `padding-mobile` | Mobile inner spacing | Same one- or two-value format |
| `margin-top`, `margin-right`, `margin-bottom`, `margin-left` | Outer spacing on one side | `margin-bottom="2rem"` |
| `margin-top-mobile`, `margin-right-mobile`, `margin-bottom-mobile`, `margin-left-mobile` | Mobile outer spacing on one side | `margin-bottom-mobile="1rem"` |
| `padding-top`, `padding-right`, `padding-bottom`, `padding-left` | Inner spacing on one side | `padding-left="1.5rem"` |
| `padding-top-mobile`, `padding-right-mobile`, `padding-bottom-mobile`, `padding-left-mobile` | Mobile inner spacing on one side | `padding-left-mobile="1rem"` |
| `list` | Square blue bullets on enclosed native bulleted lists | `list="square"` |
| `quote` | Blue styling on enclosed native Block Quotes | `quote="blue"` |

Spacing accepts non-negative rem or px lengths, or `0`. It does not accept `none` or `auto`.

There is no `list-mobile`, `quote-mobile`, arbitrary background-color setting or free-form CSS setting in version 1.2.0.

A block creates a wrapper around its content. Its own spacing is additional to the existing spacing of the headings, paragraphs and other child elements.

## 6. Control content width

**Introduced in 1.2.0.**

### 6.1 A maximum is a limit, not a forced width

~~~text
[[block max-width="60rem"]]

Your content.

[[/block]]
~~~

This group can be up to 60rem wide. It still fits within a narrower available parent. It does not force a 60rem-wide layout on a phone.

The group is centered horizontally by default. This centers the **container**; it does not center the text.

### 6.2 Width and text alignment are independent

| Marker | Container | Text |
| --- | --- | --- |
| `[[block max-width="60rem"]]` | Capped and centered | Keeps inherited alignment |
| `[[block max-width="60rem" align="center"]]` | Capped and centered | Centered |
| `[[block max-width="60rem" align="left"]]` | Capped and centered | Left-aligned |

Use `align` to control the text, not the position of the container.

### 6.3 Explicit horizontal margins take priority

An explicit left or right margin replaces automatic centering on that side. A `margin` shorthand also sets the left and right sides.

For example:

~~~text
[[block max-width="60rem" margin-bottom="2rem"]]
~~~

This opening marker keeps automatic horizontal centering because it sets only a bottom margin.

By contrast:

~~~text
[[block max-width="60rem" margin="0"]]
~~~

This sets both horizontal margins to zero, so the block is no longer automatically centered.

A local left-aligned container can use `margin-left="0"` while leaving the right margin unspecified. Agree this layout with the designer rather than changing it to solve an unrelated spacing issue.

### 6.4 Padding and border count inside the maximum

The maximum includes the block's own padding and border. It does not add gutters automatically.

~~~text
[[block max-width="60rem" padding="0 1.25rem"]]

Your content.

[[/block]]
~~~

Here the example padding is inside the 60rem maximum. It reduces the space available for the content within that maximum.

The value `1.25rem` is an example, not a replacement for every existing page gutter. In particular, fixed rem padding does not exactly reproduce percentage-based page padding.

### 6.5 Mobile width overrides

~~~text
[[block max-width="60rem" max-width-mobile="none" padding-mobile="0 1.25rem"]]

Your content.

[[/block]]
~~~

At 767 CSS pixels and below, the marker removes this block's own maximum and applies the example mobile padding. The block remains inside its parent.

Other supported forms:

| Setting | Behavior |
| --- | --- |
| Only `max-width="60rem"` | The maximum applies at every viewport |
| `max-width="60rem" max-width-mobile="40rem"` | The mobile maximum replaces the main maximum |
| Only `max-width-mobile="40rem"` | Desktop width remains unchanged; the cap applies on mobile |
| `max-width="none"` | No cap from this setting; the parent's limits still apply |
| No maximum-width settings | The block keeps the module's previous width behavior |

A mobile override is optional. A sensible main maximum already shrinks to fit a smaller parent.

### 6.6 Text groups between full-width components

A designer must first prepare a Post Body or other Rich Text host that allows full-width sections.

The intended content sequence is:

| Order | Content | Where it belongs |
| --- | --- | --- |
| 1 | Opening block paragraph | Before the first constrained text group |
| 2 | Headings, paragraphs, lists or images | Inside that text group |
| 3 | Closing block paragraph | After that text group |
| 4 | Native FAQ or Testimonial component | Outside the block |
| 5 | A new opening block paragraph | Before the next constrained text group |
| 6 | The next group of content, then its closing paragraph | Inside the next block |

Example of the text groups:

~~~text
[[block max-width="60rem"]]

Introduction and supporting content.

[[/block]]
~~~

Now insert the **real FAQ or Testimonial component** using Webflow's available component controls. Then add:

~~~text
[[block max-width="60rem"]]

The next group of content.

[[/block]]
~~~

The component's name is not a marker. Typing “FAQ” does not insert a component.

### 6.7 What maximum width cannot do

A maximum-width marker does not:

- Remove a template's outer container or page padding.
- Make an element escape a narrower parent.
- Make a section full viewport width by itself.
- Replace a component's own properties, responsive layout or interactions.
- Apply a default width to every unmarked paragraph.

If the entire Rich Text element is inside `padding-global` and `container-large`, an embedded FAQ remains inside them even when it is outside your text blocks. Ask a designer to prepare the correct host structure; see the maintenance appendix.

A component placed **inside** a width-limited group is limited with that group. Close the group before a component that needs full-width section backgrounds.

Once the host is full width, ordinary text outside a constrained group uses the host's available width. Prepare all intended text groups before publishing such a template change.

## 7. Alignment, padding and margins

### Text alignment

~~~text
[[block align="center" align-mobile="left"]]

A group that is centered on larger screens and left-aligned on mobile.

[[/block]]
~~~

Alignment values are `left`, `center` and `right`. Alignment does not change the heading level or the outer container width.

### Padding versus margin

| Setting | Meaning | Typical purpose |
| --- | --- | --- |
| `padding` | Space inside the wrapper, around its content | Inner gutters |
| `margin` | Space outside the wrapper | Separation from adjacent content |
| `space` marker | A separate empty vertical gap | Extra separation between content groups |

### Shorthand formats

| Example | Meaning |
| --- | --- |
| `padding="1rem"` | 1rem on every side |
| `padding="1rem 2rem"` | 1rem top/bottom; 2rem left/right |
| `margin="0 1rem"` | Zero top/bottom; 1rem left/right |

Only one- and two-value shorthand are supported. Three- and four-value shorthand are invalid.

### Side-specific settings

~~~text
[[block padding="1rem" padding-left="2rem" margin-bottom="2rem"]]

Your content.

[[/block]]
~~~

Within the same main or mobile settings, an explicit side overrides its shorthand regardless of the order of the attributes.

A mobile setting overrides the corresponding main side on mobile. For example, `padding-mobile="1rem"` sets all four mobile sides even if a different side was specified in the main settings.

### Existing content spacing still matters

The wrapper does not remove the normal bottom margin of an enclosed paragraph or heading. Setting `margin-bottom="0"` on the wrapper does not automatically remove the last paragraph's own margin.

If spacing seems too large, check for:

- Existing heading or paragraph margins.
- Extra empty paragraphs.
- A separate `space` marker.
- Wrapper padding and margins.
- The surrounding section's spacing.

Use the agreed component spacing as the starting point. Ask a designer about structural or stylesheet changes instead of compensating with repeated extra markers.

## 8. Square blue bulleted lists

**Available since 1.0.0.**

1. Create a normal paragraph containing `[[block list="square"]]`.
2. Press Enter.
3. Use Webflow's native **bulleted list** tool and enter the actual list items.
4. After the list, leave list mode and create a normal paragraph containing `[[/block]]`.

~~~text
[[block list="square"]]

Create the actual bulleted list here using Webflow's list tool.

[[/block]]
~~~

Replace the explanatory middle paragraph with the real list. Typing hyphens or bullet characters as ordinary text does not create the native list that this feature styles.

The result uses square RG-darker bullets. Native nested bulleted lists owned by this Rich Text receive the same square style. Numbered lists keep their numbering, and lists outside the group keep their existing appearance.

You can combine the list modifier with width, alignment, spacing or the blue-quote modifier on the same opening marker.

For maintainers, the supplied list style uses:

| Property | Value |
| --- | --- |
| Bullet color | `rg-darker`, fallback `#002F50` |
| Bullet size | `0.4375rem` square |
| Corner radius | `0.0625rem` |
| Text inset | `0.9375rem` |
| Gap between adjacent list items | `1rem` |

These describe the shipped stylesheet, not editable marker options. Existing list text sizes are retained.

## 9. Blue quotes

**Introduced in 1.1.0.**

1. Create a normal paragraph containing `[[block quote="blue"]]`.
2. Press Enter and enter the quotation.
3. Apply Webflow's native **Block Quote** formatting to the quotation only.
4. After the quote, return to a normal paragraph and enter `[[/block]]`.

~~~text
[[block quote="blue"]]

Their team helped us find the right solution for our family.

[[/block]]
~~~

In this example, the middle paragraph must become a native Block Quote. The marker paragraphs must stay outside the quote.

The published style uses:

| Property | Behavior |
| --- | --- |
| Text color | RG blue, fallback `#004F85` |
| Default font style | Normal rather than automatically italic |
| Left border | `0.125rem` RG blue at 15% opacity |
| Line height | `1.2` |
| Vertical padding | Zero |
| Font size, horizontal padding and outer margins | Retained from the existing quote design |

Manually applied bold, italic and links inside the quote are retained. Quotation marks are not inserted automatically.

The modifier styles actual Block Quotes; it does not convert an ordinary paragraph into a quote. Quotes outside the group keep their existing style.

One group can contain several native quotes. Combine settings on the same opening marker rather than nesting a second block around the quote.

## 10. Extra vertical space

Use a standalone `space` marker for a separate extra gap:

~~~text
[[space height="2rem"]]
~~~

Place it in its own normal paragraph. There is **no closing marker**.

| Setting | Required? | Example |
| --- | --- | --- |
| `height` | Yes | `height="2rem"` |
| `height-mobile` | No | `height-mobile="1rem"` |

Responsive example:

~~~text
[[space height="2rem" height-mobile="1rem"]]
~~~

Both values accept non-negative rem or px lengths, or `0`. A mobile-only height without `height` is invalid.

A spacer adds a gap in addition to the surrounding content's normal spacing. Use it intentionally; repeated empty paragraphs are harder to control.

## 11. Links

**Automatic text-link underlines were introduced in 1.1.0.**

Create links with Webflow's normal link tool. Set the destination and new-tab behavior there. No marker is needed for an ordinary Rich Text text-link underline.

Text links in paragraphs, headings, lists, quotes and captions receive an underline automatically, including existing content and content inserted later.

| Item | Behavior |
| --- | --- |
| Ordinary Rich Text text link | Underlined automatically |
| Link destination and new-tab setting | Retained |
| Native bold and italic in a link | Retained |
| Buttons and Link Blocks in components | Keep their own design |
| Link outside a Rich Text element | Unaffected by this module |
| `underline="false"` around a link | Does not remove its automatic underline |

Use native link controls to change a URL. Markers do not create or edit destinations.

## 12. Mobile settings

Mobile overrides apply at **767 CSS pixels and below**, covering Webflow Mobile landscape and Mobile portrait. Above that breakpoint, the main values apply.

| Feature | Main setting | Mobile override |
| --- | --- | --- |
| Inline font size | `size` | `size-mobile` |
| Block text alignment | `align` | `align-mobile` |
| Block maximum width | `max-width` | `max-width-mobile` |
| Block outer spacing | `margin` | `margin-mobile` |
| One outer side | For example, `margin-bottom` | `margin-bottom-mobile` |
| Block inner spacing | `padding` | `padding-mobile` |
| One inner side | For example, `padding-left` | `padding-left-mobile` |
| Separate vertical gap | `height` | `height-mobile` |

Color, underline, square-list styling and blue-quote styling do not have mobile-specific marker settings.

Main values apply on all screens unless a valid mobile override replaces them. You do not need mobile overrides simply because the content is viewed on a phone.

Example:

~~~text
[[block max-width="60rem" align="center" align-mobile="left" padding="1.5rem" padding-mobile="1rem" margin-bottom="2rem" margin-bottom-mobile="1rem"]]

Your responsive group.

[[/block]]
~~~

Check Mobile Portrait after publishing. These settings do not replace the embedded components' own responsive behavior.

## 13. Complete color palette

Use a palette name when you want the color to follow the site's registered Webflow variable. Use a HEX value when you deliberately need that fixed registered color.

Only the registered six-digit HEX values below are accepted. HEX is case-insensitive; a random six-digit HEX outside this palette is still invalid.

| Name | Registered fallback / fixed HEX |
| --- | --- |
| `rg` | `#004F85` |
| `rg-darker` | `#002F50` |
| `rg-dark` | `#003F6A` |
| `rg-darkest` | `#000D15` |
| `rg-light` | `#6695B6` |
| `rg-lighter` | `#CCDCE7` |
| `rg-lightest` | `#E5EDF3` |
| `rg-lightest-2` | `#F0F4F8` |
| `rg-button-light` | `#D6E3EB` |
| `rg-button-lighter` | `#EBF1F5` |
| `white` | `#FFFFFF` |
| `beige` | `#CFBAAF` |
| `grey300` | `#434D56` |
| `text` | Color Scheme 1 text variable; fallback `#434D56` |
| `neutral` | `#858585` |
| `neutral-light` | `#B6B6B6` |
| `neutral-lighter` | `#E6E7E7` |
| `neutral-lightest` | `#F9F9F9` |
| `neutral-dark` | `#545454` |
| `neutral-darker` | `#242424` |
| `neutral-darkest` | `#00101B` |
| `error` | `#C5192A` |

Examples:

~~~text
[[text color="rg-darker"]]A registered variable-based color[[/text]]
~~~

~~~text
[[text color="#002F50"]]A registered fixed HEX color[[/text]]
~~~

The name `text` is an explicit reference to the **Color Scheme 1** text variable. It does not mean “inherit any surrounding text color.” To keep the inherited color, omit the color setting.

When the palette changes, named colors continue to follow their variables. A developer must update the allowlist and this reference if new fixed HEX colors are required.

## 14. Practical recipes

These are syntax examples. Use approved project values and preserve the page's heading hierarchy.

### Recipe A — highlight a phrase

~~~text
We help you [[text color="rg" underline="true"]]plan for the future[[/text]].
~~~

Apply native bold or italic separately if needed.

### Recipe B — a constrained text section

~~~text
[[block max-width="60rem" padding="0 1.25rem"]]

A native heading created with Webflow's heading tool.

Your supporting paragraphs.

[[/block]]
~~~

The first content paragraph is an instruction to create a real heading, not a heading-format command.

### Recipe C — an introduction with smaller mobile text

~~~text
[[text size="1.5rem" size-mobile="1.125rem"]]An introduction to the topic.[[/text]]
~~~

Keep this complete pair inside one text element.

### Recipe D — a width-limited blue quote

~~~text
[[block max-width="40rem" quote="blue" margin-bottom="2rem"]]

Create a native Block Quote here.

[[/block]]
~~~

Apply native Block Quote formatting to the middle content. Both width and quote styling belong on the same opening marker.

### Recipe E — a width-limited square list

~~~text
[[block max-width="60rem" list="square" padding="0 1.25rem"]]

Create a real bulleted list here.

[[/block]]
~~~

Use the native list tool for the middle content.

### Recipe F — format selected words inside a content group

~~~text
[[block max-width="60rem" margin-bottom="2rem"]]

Our approach combines [[text color="rg"]]security[[/text]] and flexibility.

[[/block]]
~~~

A text range inside a block is supported. A second block inside this block would not be supported.

### Recipe G — full-width component between text groups

Create the first width-limited group as in Recipe B. Close it. Insert the actual FAQ or Testimonial component. Then create a new width-limited group after it.

This works only if the page's Rich Text host has been prepared for full-width components. The marker alone does not remove an existing outer container.

## 15. Troubleshooting

Start with the exact marker spelling, paragraph boundaries and loaded version. Avoid changing layout styles to fix a marker that has not been processed.

| Symptom | Likely cause | What to check or change |
| --- | --- | --- |
| Markers are visible while editing | Expected editing behavior | Inspect the published staging page outside the editor |
| Block markers are visible on the published page | Marker and content share one paragraph | Replace the boundary soft breaks with real Enter-created paragraphs |
| The markers appear on separate lines but still do not work | Shift+Enter created line breaks, not paragraphs | Make the opening and closing markers separate normal paragraphs |
| A width block remains literal | Misspelled setting or an older script | Check `max-width` spelling and JavaScript version 1.2.0 |
| A marker includes `max-with` | Missing letter in the setting | Replace it with `max-width` |
| A marker includes `\"` around its value | Escaped quote characters were pasted literally | Remove the backslashes; use plain double quotes |
| A marker remains literal after pasting | It was pasted into a code block, heading or other unsuitable structure | Use normal paragraphs for block and space markers |
| Everything is literal even with correct syntax | Module missing, wrong element type, editing mode or blocked script | Ask a maintainer to check the installation; ensure the output is a native Rich Text element |
| Some settings work but a new setting does not | CSS/JS versions differ or an old duplicate is loaded | Check both asset references and `window.RGRichText.version` |
| A block marker has two `padding` attributes | Duplicate setting | Keep one value or use a side-specific setting |
| A marker uses `padding="1rem 2rem 1rem"` | Unsupported three-value shorthand | Use one/two values and explicit sides |
| A marker uses `margin="auto"` or `max-width="100%"` | Unsupported value | Use the documented length formats; omit horizontal margins for automatic cap centering |
| A color does not apply and the marker remains | Unregistered HEX or color name | Choose a value from the palette table |
| An inline text range spans paragraphs | Unsupported text range | Keep each pair within one text element |
| Nested blocks remain visible | Marker nesting is unsupported | Combine settings on one opening marker |
| The quote stays a normal paragraph | No native Block Quote was created | Apply Webflow's Block Quote tool to the quote content only |
| Square bullets do not appear | The items are ordinary text or an ordered list | Create a native bulleted list |
| A space marker does not work | Missing main height, closing tag or wrong paragraph type | Use one normal paragraph with `[[space height="2rem"]]` |
| A text group is not centered | Horizontal margins explicitly override auto-centering | Check `margin`, `margin-left` and `margin-right`, including mobile overrides |
| Text is centered but the container position is unchanged | `align` controls text alignment | Use maximum width for a centered limited container |
| A FAQ background is still constrained | An outer page/template container still limits the Rich Text | Ask a designer to inspect the ancestor wrappers |
| A component became narrower | It was inserted inside a capped text group | Move it after the closing block paragraph |
| Text becomes too wide after a template change | Some intended text groups are unmarked | Wrap those groups before publishing the full-width host |
| Spacing is too large | Wrapper spacing, child margins, a spacer or empty paragraphs add together | Inspect the relevant layers rather than adding another compensating marker |
| `underline="false"` does not remove a link underline | Expected link behavior | Use the approved link design; the setting adds no extra underline |
| A correction is saved but the published result is unchanged | The page was not republished, a different domain was published or cached HTML is being viewed | Publish to the intended staging domain and reload; ask a maintainer to inspect the actual loaded references if needed |

Invalid or unknown marker settings are left visible rather than silently consuming the content. Correct the source marker and republish. An invalid setting can stop the **whole affected marker pair** from being converted.

If you need help, provide the page URL, the exact marker text, whether you used Enter or Shift+Enter, and a screenshot of the editor structure. State whether the problem occurs on the published page or only while editing.

## 16. Before publishing

For a page using these features:

1. Confirm heading levels, links, images and lists use the correct native elements.
2. Check marker spelling, double quotes and supported values.
3. Make every block and space marker a separate normal paragraph.
4. Confirm there are no nested block pairs or unclosed ranges.
5. Keep full-width components outside constrained text groups.
6. Save and publish to the intended staging domain.
7. Check Desktop and Mobile Portrait outside the editor.
8. Confirm valid markers have disappeared, widths and gutters are correct, links work, and embedded FAQ/Testimonial behavior is retained.
9. Publish to production using the project's normal approval and publishing process.

A preview or code test does not by itself confirm that the correct files and content reached the published staging page.

## 17. Maintenance appendix

This section is for designers, developers and the people responsible for publishing. Content editors can use the main guide without changing these settings.