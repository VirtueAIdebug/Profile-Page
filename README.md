1.Differentiate between %, px, rem, and em
In CSS, units are divided into Absolute (fixed) and Relative (flexible).

   
Absolute Units
px (Pixels): These are fixed-size units. 1px is one dot on your screen.

Best for: Borders or thin lines where you want a precise, non-changing size.

Downside: They don't scale. If a user changes their browser's text size settings, px stays the same, which can be bad for accessibility.

Relative Units%

(Percentage): Relative to the parent element.

Use case: If a div is 500px wide and you set the child img to width: 50%, the image will be 250px wide

em: Relative to the font-size of the element itself (or its parent).

Example: If your text is 16px, 2em equals 32px.

Best for: Padding or margins that should grow or shrink alongside the text.

rem (Root em): Relative to the HTML (root) font-size.

By default, most browsers use 16px as the root size.

Why it’s the pro choice: It’s consistent. 2rem will always be $16 \times 2 = 32px$, no matter how many nested divs you have. It respects user accessibility settings.
Unit,  Relative to...,  Usage
px,  Nothing (Fixed),  "Borders,   small icons."
%,  Parent Container,  Responsive layouts  (columns).
em,  Current/Parent Font,  Internal spacing (padding).
rem,  Root (HTML) Font,  "Everything else   (font-size, margins)."


2.Why we prefer to use Class instead of Id in CSS
While an id works perfectly fine for styling, the tech community prefers classes for three main reasons:

A. Reusability (The "Template" Rule)
ID: An ID is unique. You can only use #my-button once per page.

Class: You can use .btn-style on 50 different buttons.

Why it matters: In your profile card project, you might have five "info-groups." Using a class allows you to style them all with one block of code instead of writing five separate IDs.

B. Specificity (The "Weight" Rule)
In CSS, there is a "ranking" system. IDs are much "heavier" than classes.

If you style a button with an ID, it is very hard to override that style later with another class.

Classes are "lighter," making your CSS easier to manage and change as your project grows.

C. Teamwork and Scalability
In professional environments like Kode10x, you want your code to be flexible.

IDs are usually reserved for JavaScript (to find a specific element to add logic to) or for Linking (anchors in a URL).

Classes are reserved for Styling. Keeping these separate makes your code cleaner and easier for a teammate to read.
