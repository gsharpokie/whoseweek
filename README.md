# Whose Week Is Longer?

An interactive balance scale built on federal time-diary data. Students predict whether moms or dads in married couples with kids put in more hours, then load the scale one hour at a time: paid work, caregiving, cleaning, cooking, chores, errands, and driving kids. The answer changes depending on what you count, which families you compare, and what a survey can measure in the first place. By Gwen Sharp.

**Live site:** https://gsharpokie.github.io/whoseweek/

## What it does

- **A prediction** about married parents who both work full time, then the reveal.
- **The scale.** A clock throws one shape per hour onto each parent’s side, and the scale tips. Students choose who works for pay (both parents full time; mom part time; mom not employed), how old the kids are, and which of seven kinds of work go on the scale. Leisure floats above as balloons that don’t weigh anything. An ⓘ next to each kind of work explains what it includes.
- **What this scale can’t weigh:** doing two things at once, the mental work of running a household, commuting, and the fact that every hour weighs the same.
- **Who’s the headline about?** Six accurate headlines. Students check which families each one is true for, then get feedback with the numbers, including when the answer changes with the kids’ ages.
- **More to know about these numbers,** a table of all the numbers (closed until opened), things to ponder, and sources.
- **Start over** resets everything, including the prediction.

Nothing a student enters is saved or sent anywhere.

## For instructors

- The headline quiz works well in pairs: each pair takes two headlines and reports back on which families they’re true for.
- Ask students to write their own headline from the scale, then trade with a partner and decide which families it describes.
- Link to `https://gsharpokie.github.io/whoseweek/#scale` to skip the prediction (for example, on a projector).

## Updating the numbers

Open `index.html` on GitHub, select the pencil icon, and look in the `<script>` section:

- `const DATA = [` holds the nine groups (three work arrangements × three kids’ ages) as average hours per day, copied from BLS Table A-7. The comment above it lists what each of the 12 numbers is. If BLS publishes a newer version of Table A-7, replace the numbers and update the years in the subtitle above the scale, the “More to know” section, and the sources.
- `const DEFS = [` holds the ⓘ definitions.
- `const HEADS = [` holds the six headlines. The feedback is calculated from the data, so it updates on its own.
- The figures in “What this scale can’t weigh” (on-duty time, commute times) are typed into the page text. Update them by hand.

## Turning on the site (one time)

Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, and select **Save**. Keep Issues turned on so the correction and accessibility links work.

## Sources

U.S. Bureau of Labor Statistics. 2020. “Table A-7. Time Spent in Primary Activities by Married Mothers and Fathers by Employment Status of Self and Spouse, Average for the Combined Years 2015–19.” American Time Use Survey. U.S. Bureau of Labor Statistics. 2026. “American Time Use Survey—2025 Results,” Table 10. U.S. Census Bureau. 2025. “Commuting Characteristics by Sex,” American Community Survey 1-Year Estimates, 2024, Table S0801. Le Barbanchon, Thomas, Roland Rathelot, and Alexandra Roulet. 2021. “Gender Differences in Job Search: Trading off Commute against Wage.” *Quarterly Journal of Economics* 136(1):381–426. Grall, Timothy. 2020. “Custodial Mothers and Fathers and Their Child Support: 2017.” U.S. Census Bureau. Daminger, Allison. 2019. “The Cognitive Dimension of Household Labor.” *American Sociological Review* 84(4):609–633. Links are on the page.

## Accessibility

This site aims to meet [WCAG 2.1](https://www.w3.org/TR/WCAG21/) Level AA, so it works for people who use screen readers, keyboards, or screen magnification.

- All buttons, checkboxes, and links can be reached and used with a keyboard, and show a visible outline when selected.
- The scale has a text equivalent: each parent’s hours are listed beside it, and a sentence under it states the totals and the difference.
- The animation can be turned off with the **Animate** checkbox, and it starts off for anyone whose device is set to reduce motion.
- The ⓘ definitions open with a click, a tap, or the keyboard, and close with Escape.
- Each kind of work has its own shape as well as its own color, so color isn’t the only way to tell them apart.
- Text meets WCAG AA color contrast standards in both light and dark mode.
- Pages fit narrow phone screens without sideways scrolling.

I checked it in November 2026 with automated accessibility testing (axe-core) plus keyboard and small-screen checks. It hasn’t yet been tested by people who use screen readers every day, so there may be problems I haven’t caught. If something doesn’t work for you, please [let me know](https://github.com/gsharpokie/whoseweek/issues/new).

## Author

Created by Gwen Sharp ([@gsharpokie](https://x.com/gsharpokie)).

## License

© 2026 Gwen Sharp. Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): you may share and adapt it for noncommercial purposes with credit. See [LICENSE](LICENSE).
