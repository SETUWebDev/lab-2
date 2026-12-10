# Lab Sheet 2: Colour

This lab builds on Section 2 (Introduction to CSS: rules, classes, external style sheets and the cascade) and on the website you built in the Revision lab. Exercises 1 to 6 practise each part of Section 3. Extension 7 brings it all together on your own Introduce yourself site.

Hand in by committing and pushing every exercise to this repository, which already holds the starter files.

The full brief, with live previews and automatic checks for every exercise, is in **Lab 2** on the course site (Section 3).

> **Due date to be confirmed.**
>
> **Comments (header and body) should be included in all files.**
>
> **Declare any AI use: an AI: line in every commit message, and AI-DISCLOSURE.md filled in (see Using AI).**

## Your progress

Tick each one off as you commit it (edit this README on github.com, or in VS Code).

- [ ] Exercise 1: Six ways to write a colour (`E1.html`)
- [ ] Exercise 2: A palette with a job (`E2.html`, `E2.css`)
- [ ] Exercise 3: See-through, not faded (`E3.html`)
- [ ] Exercise 4: Contrast audit (`E4.html`)
- [ ] Exercise 5: More than colour (`E5.html`)
- [ ] Exercise 6: Gradients with a purpose (`E6.html`)
- [ ] Extension 7: Colour your own site (the `E7` folder)
- [ ] `AI-DISCLOSURE.md` filled in, and an `AI:` line in every commit message

## Exercise 1: Six ways to write a colour

Using an internal style sheet, give each of the six swatches a background colour written in a different way.

- .sw1: a named colour, such as teal
- .sw2: a 6-digit hex colour, such as #0ea5e9
- .sw3: a 3-digit short hex colour, such as #f60
- .sw4: rgb(), such as rgb(124 58 237)
- .sw5: hsl(), such as hsl(330 80% 45%)
- .sw6: a colour with an alpha value, so the stripes behind it show through

- [ ] Make sure every label is readable: set a text colour where you need one, so each swatch reaches 4.5:1 contrast.
- [ ] Add a comment next to each rule saying which colour model it uses.

**Commit as:** `E1.html`

## Exercise 2: A palette with a job

E2.html is a cut-down version of the home page from your Revision lab website. Give it a 60-30-10 colour palette in an external style sheet, E2.css.

- [ ] Choose four colours and store them as custom properties in :root: --main (60%, the page background), --second (30%, header and footer), --accent (10%, links and the button) and --text (body text).
- [ ] Use the variables with var(): the body background and text, the header and footer, nav links, and the Email me button.
- [ ] Every piece of text must reach at least 4.5:1 contrast with its background. Use the checker in the Contrast chapter or your browser's DevTools.

```css
:root {
  --main: #f8fafc;
  --accent: #f97316;
}
body { background-color: var(--main); }
.button { background-color: var(--accent); }
```

**Commit as:** `E2.html`, `E2.css`

## Exercise 3: See-through, not faded

The hobby page header has a busy striped background, so the text on it is hard to read. Fix it with transparency, choosing the right tool each time.

- [ ] Give .panel a semi-transparent light background using an alpha value (for example rgb(255 255 255 / 85%) or #ffffffd9), so the stripes show through but the text stays sharp. Do not use opacity on the panel.
- [ ] The 'Wednesday swim (full)' button is not available. Fade it with opacity.
- [ ] Give the panel a semi-transparent border too, written as an 8-digit hex colour.
- [ ] Make sure the heading and paragraph reach at least 4.5:1 contrast.

**Commit as:** `E3.html`

## Exercise 4: Contrast audit

E4.html is a class timetable page. Five pieces of text on it fail the WCAG contrast minimums. Fix each one by changing a colour, keeping the page's look as close to the original as you can.

- .fix1: the large page heading (needs 3:1, because it is large text)
- .fix2: the grey introduction paragraph (needs 4.5:1)
- .fix3: the yellow notice (needs 4.5:1; keep a yellow or amber background)
- .fix4: the green Book a slot button (needs 4.5:1; keep a green background)
- .fix5: the footer text (needs 4.5:1)

- [ ] For each fix, add a comment recording the ratio before and after, for example /* fix2: was 2.5:1, now 7.0:1 */

**Commit as:** `E4.html`

## Exercise 5: More than colour

E5.html shows a sign-up form and a list of orders. Right now, colour is the only thing telling users which field is wrong and which orders are late. Fix it so everything works for someone who cannot see colour.

- [ ] Add a message under each field, in a `<p class="msg">`: for example 'Error: enter a full email address, like sam@example.com' and 'That username is free'. A symbol such as a cross or a tick helps too. Messages must reach 4.5:1 contrast.
- [ ] Add the words Paid, Pending and Overdue after the coloured dots.
- [ ] Mark the email field as required: add the required attribute and the word 'required' to its label.
- [ ] Underline links in the paragraph.
- [ ] Remove outline: none and add a clearly visible :focus-visible style, for example outline: 3px solid #f59e0b; outline-offset: 2px;
- [ ] Test it: view the page in greyscale (Chrome DevTools, Rendering panel, Emulate vision deficiencies) and check the meaning is still clear.

**Commit as:** `E5.html`

## Exercise 6: Gradients with a purpose

E6.html is the top of a CV page for your website. Use each kind of gradient where it does a job.

- [ ] Banner: a linear-gradient background, with a solid background-color as a fallback. The name and subtitle must reach 4.5:1 against the fallback colour.
- [ ] Skill rings: turn each .ring into a progress ring with a conic-gradient that matches its percentage (HTML 80%, CSS 60%, JavaScript 25%).
- [ ] Page: add a soft radial-gradient glow to the body background.

```css
.banner { background-color: #1e1b4b;
          background-image: linear-gradient(120deg, #1e1b4b, #7c3aed); }
.html { background-image: conic-gradient(#7c3aed 0 80%, #e2e8f0 0); }
```

**Commit as:** `E6.html`

## Extension 7: Colour your own site

Bring everything together on the website you built in the Revision lab. Copy the whole site into the E7 folder of this repository so your marked Revision work is not changed, then add a style sheet called colour.css.

- [ ] Link colour.css from every page with `<link rel="stylesheet" href="colour.css">`.
- [ ] Store a 60-30-10 palette as custom properties in :root, and use only those variables for colours.
- [ ] Every piece of text reaches 4.5:1 (large text 3:1). Check each pair with DevTools or the contrast checker, and record the ratios in a comment at the top of colour.css.
- [ ] Use at least one gradient and at least one alpha (see-through) colour, each where it does a job.
- [ ] Links are underlined or otherwise clearly marked, and keyboard focus is clearly visible with :focus-visible.
- [ ] Nothing relies on colour alone.
- [ ] Stretch: support dark mode with color-scheme: light dark and light-dark(), and check your contrast in both themes.
- [ ] Validate your HTML at validator.w3.org and your CSS at jigsaw.w3.org/css-validator.

**Commit in:** the `E7` folder

## Handing it in: commit and push

There's no saving to a share drive. **Your work is handed in when you push it to this repository.** Whatever is here at the deadline is what gets marked.

1. **Accept the invitation** from GitHub (check your email) so you can push to this repository.
2. **Clone** it to your computer:
   - **VS Code:** *Source Control* → *Clone Repository* → paste this repository's address.
   - **GitHub Desktop:** *File* → *Clone repository*.
   - **Command line:** `git clone <this repository's address>`
3. Work in the cloned folder: edit the starter files that are already here (`E1.html`, `E2.html` …). Open them in **Chrome** to check them. The same exercises are on the course site, with live previews and automatic checks: copy your finished code back into these files.
4. **Commit** each time you finish an exercise, with a short message saying what you did, e.g. "Finish exercise 2", and a last line saying whether you used AI (see *Using AI* below). Little and often is best: your commit history shows how you built your work.
5. **Push** your commits to GitHub. Check on github.com that your latest work is there.

Commits pushed after the deadline aren't marked.

## Using AI

AI is allowed in this module, but you must declare it, **as you go** and **at the end**. Together they keep a history of how you worked.

- **Every commit message ends with a line starting `AI:`** that says whether and how you used AI for that work:

  ```
  Finish exercise 2

  AI: ChatGPT explained :nth-child; I wrote the selectors myself
  ```

  or simply `AI: none`. In **VS Code**, press Enter for a new line in the commit message box. In **GitHub Desktop**, put it in *Description*. On the **command line**: `git commit -m "Finish exercise 2" -m "AI: none"`.
- **Pasting in code from AI?** Commit it unchanged first (`AI: pasted from Copilot`), then commit your own changes, so the difference between the two commits shows exactly what you changed.
- **Before the deadline, fill in [`AI-DISCLOSURE.md`](AI-DISCLOSURE.md)**: whether you used AI, where, your prompts or share links, the code you got, how you changed it, and what you learned. Commit it with your work.

## Feedback

After marking, your mark and feedback appear in this repository as `FEEDBACK.md`.
