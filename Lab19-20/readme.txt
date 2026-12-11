EXPERIMENT NO. 11 HTML AND CSS STYLING

AIM Create a webpage and style it using inline, internal, and external
CSS, demonstrating selectors, colors, units, typography, and basic text
styling.

FILES REQUIRED 1. index.html 2. style.css

1.  HTML CODE (save as index.html)

<!DOCTYPE html>
My Personal Webpage

My Personal Webpage
        <h2>About Me</h2>
        <p>Hello! I am a student learning HTML and CSS.</p>
        <p class="highlight">I enjoy learning web development.</p>

        <!-- Inline CSS -->
        <p style="color: green; font-size: 20px;">
            This paragraph is styled using inline CSS.
        </p>
    </div>

2.  EXTERNAL CSS CODE (save as style.css)

body { margin: 20px; }

h2 { color: purple; text-decoration: underline; }

div { border: 2px solid navy; padding: 10px; }

3.  EXPLANATION

4.  HTML: HTML is used to create the structure and content of a webpage.

5.  CSS: CSS is used to style the webpage, such as changing colors,
    fonts, spacing, and layout.

6.  Inline CSS: CSS written inside an HTML element using the style
    attribute.

7.  Internal CSS: CSS written inside the

    tag in the HTML head section.

8.  External CSS: CSS written in a separate .css file and connected
    using the tag.

9.  Element selector: Selects HTML elements by tag name, such as body,
    h1, and p.

10. Class selector: Selects elements using a class name. It starts with
    a dot (.), for example .highlight.

11. ID selector: Selects an element using its ID. It starts with #, for
    example #about.

12. Colors: CSS color properties change text and background colors.

13. Units: px is a fixed pixel unit; % is relative to the parent
    element.

14. Typography: Font family, font size, and line height control how text
    looks.

15. Text styling: Properties such as text-align, text-decoration, and
    font-weight change text appearance.

16. HOW TO RUN

17. Create a folder named Experiment11.

18. Open the folder in VS Code.

19. Create two files: index.html and style.css.

20. Paste the matching code into each file.

21. Keep both files in the same folder.

22. Open index.html in a browser or use Live Server.

EXPECTED RESULT A light-blue webpage appears with a centered dark-blue
heading, a white About Me section, styled paragraphs, and a green
paragraph created using inline CSS.

NOTE The screenshot shows the beginning of the HTML and internal CSS.
The remaining example above is a simple complete demonstration of the
experiment’s stated aim.
