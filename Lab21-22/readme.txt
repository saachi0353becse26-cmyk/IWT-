AIM Create a student profile webpage demonstrating element, class, ID,
attribute, and combined selectors along with specificity and
inheritance.

FILES REQUIRED 1. index.html 2. style.css

1.  HTML CODE (save as index.html)

<!DOCTYPE html>
Student Profile
        <h1 id="student-name">Student Profile</h1>

        <p class="info">Name: Dolly</p>
        <p class="info">Course: B.Tech CSE</p>
        <p class="info">Year: First Year</p>

        <a href="https://example.com" target="_blank">Visit Website</a>

        <button type="button" class="profile-button">Contact</button>
    </div>

2.  CSS CODE (save as style.css)

/* Element selector */ body { font-family: Arial, sans-serif;
background-color: #eaf4ff; color: #333; }

/* Class selector */ .profile-card { width: 350px; margin: 50px auto;
padding: 20px; background-color: white; border: 2px solid steelblue;
border-radius: 10px; }

/* ID selector */ #student-name { color: darkblue; text-align: center; }

/* Attribute selector */ a[target=“_blank”] { color: green;
text-decoration: none; }

/* Combined selector */ .profile-card p.info { font-size: 17px; margin:
10px 0; }

/* Element selector for button */ button { padding: 8px 14px;
background-color: steelblue; color: white; border: none; border-radius:
5px; }

/* Class selector */ .profile-button { cursor: pointer; }

/* Demonstrating inheritance: The body text color and font family are
inherited by child elements unless another rule overrides them. */

3.  EXPLANATION

4.  Element selector: Selects HTML elements by their tag name, for
    example body, p, and button.

5.  Class selector: Selects elements having a particular class. It
    begins with a dot (.), for example .profile-card.

6.  ID selector: Selects the element with a particular ID. It begins
    with #, for example #student-name.

7.  Attribute selector: Selects elements based on an attribute or its
    value, for example a[target=“_blank”].

8.  Combined selector: Selects an element by combining selectors, for
    example .profile-card p.info.

9.  Specificity: Specificity decides which CSS rule is applied when
    multiple rules target the same element. In general, an ID selector
    has higher specificity than a class selector, and a class selector
    has higher specificity than an element selector.

10. Inheritance: Some CSS properties, such as color and font-family, can
    pass from a parent element to its child elements unless another rule
    overrides them.

11. HOW TO RUN

12. Create a folder named Experiment12.

13. Open the folder in VS Code.

14. Create two files: index.html and style.css.

15. Paste the HTML code into index.html.

16. Paste the CSS code into style.css.

17. Keep both files in the same folder.

18. Open index.html in a browser or use Live Server.

EXPECTED RESULT A student profile card appears on a light-blue
background. It displays a centered dark-blue heading, student details, a
green website link, and a blue Contact button.

NOTE The uploaded image shows the aim and the beginning of the HTML
document. The remaining code and explanations in this readme are a
simple complete example prepared to demonstrate all selector topics
named in the aim.
