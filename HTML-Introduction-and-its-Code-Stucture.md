## Key Points About HTML
### HTML Definition
HTML (HyperText Markup Language) is the standard language for creating web pages. It provides the structure of a webpage, allowing you to organize content like text, images, and links.
<hr>
**Key Features of HTML**

**Structure**: HTML forms the skeleton of a webpage.<br>
**Elements**: Building blocks of HTML, enclosed in '<' & '>' tags (e.g., <_p_>, <_div_>).<br>
**Attributes**: Provide additional information about an element (e.g., class, id, href).<br>
**Static Content:** HTML itself is not dynamic; JavaScript or CSS adds interactivity and styling.<br>
**Cross-Browser:** HTML is supported by all modern web browsers.
<hr>
** Basic HTML Document Structure**

An HTML file follows a specific structure:<br>
![struct](https://github.com/user-attachments/assets/0996d5a2-d41e-4603-b52e-0cecc2f6d189)

#### HTML Structure Breakdown
**<_!DOCTYPE html_>**<br>
Declares the document as HTML5.<br>
Ensures the browser knows how to render the page.<br>

**<_html_>**<br>
Root element of the HTML document.<br>
Contains all other elements.<br>

**<_head_>**
<br>
Contains meta-information about the page (not visible to users).<br>
Includes <_title_>, <_meta_> tags, stylesheets, and scripts.<br>
**<_body_>**
<br>
Contains all content visible to the user (text, images, videos, links, etc.).<br>
**Common Tags**
<br>
Headings: <_h1_> to <_h6_> for titles and subtitles.<br>
Paragraphs: <_p_> for blocks of text.<br>
Links: <_a_> for hyperlinks.<br>
Images: <_img_> for displaying pictures.<br>
Lists: <_ul_> (unordered) and <_ol_> (ordered) with <_li_> items.<br>
Divisions: <_div_> for grouping elements.<br>
<hr>
<p>
**Key HTML Attributes**
class: Used for styling multiple elements with CSS.<br>
id: Unique identifier for a single element.<br>
href: Specifies the URL for a link (<_a_>).<br>
src: Specifies the source file for images (<_img_>).<br>
alt: Describes an image for accessibility and SEO.<br>
</p>
<hr>
<p>
**Best Practices**<br>
Use semantic elements (<_header_>, <_footer_>, <_article_>) to improve readability and SEO.<br>
Always close tags (or use self-closing ones like <_img_ />).<br>
Indent nested elements for clarity.<br>
Validate your HTML with tools like the [W3C Validator](https://validator.w3.org/).</p>