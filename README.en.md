# write-html

[Italiano](README.md) · English

"Make Your Form" is a web page made at university in 2019: it builds an HTML form one piece at a time, shows it
as it grows and, at the end, gives its complete code. A second part creates on the fly a small page with
input and output fields and a JavaScript script that connects them. Everything lives in one file, `index.html`,
in HTML and JavaScript, with jQuery 1.3.2 loaded from Google's CDN.

## How to open it

- **In the browser**: just open `index.html`, no server or installation needed. An internet connection is only
  needed to download jQuery, which is used by the INPUT OUTPUT part.
- **With GitHub Pages**: `index.html` is at the root, so it is enough to publish the `main` branch, folder `/`,
  from Settings → Pages.

## Make Your Form

The left column of the start page sets up the `<form>` tag:

| Field | Initial value | Becomes |
|---|---|---|
| TITLE | empty | the page's `<title>` |
| NAME | `mioForm` | the form's `name` attribute |
| ACTION | a space | `action` |
| METHOD | `get` | `method` |
| ONSUBMIT | a space | `onSubmit` |

**Start!** replaces the page with the editor and, below it, the preview of the form, which at first is just the
`<form ...>` tag. The editor has two boxes:

- **[BODY] - ADD ELEMENTS**: the HTML code to add to the form, for example `<input type="text" name="nome">`;
- **[HEAD] - INSERT SCRIPTS**: the scripts to put in the `<head>`. It starts with an open `<script>`, which has
  to be closed with `</script>`: until it is, the buttons (except show) answer "close the script.".

| Button | What it does |
|---|---|
| write | adds the contents of the BODY box to the form and updates the preview |
| undo | removes the last addition; the initial `<form>` tag stays |
| redo | puts back the addition that was removed |
| show | shows the code made so far in an alert |
| save | assembles the complete page (title, scripts, closed form): shows it in an alert, writes it into the text line at the bottom and, with a line break after each tag, into the BODY box |
| load | rebuilds the page with the current script from the HEAD box |

The script in the HEAD box runs in the page together with the preview, so the form can actually be tried out.
The BODY box does not clear itself: after write, its contents have to be replaced with the next element, and
after save it holds the whole page. Nothing is saved to disk: a click on the text line at the bottom selects all
the code, ready to copy. Reloading the page loses the work.

## Input Output

The right column creates a page for trying out a script with some inputs and outputs. You choose the number of
inputs (N# INPUT, 2 at first) and of outputs (N# OUTPUT, 1) and press **Start to Code!**. The new page has:

- on the left, one row per input: a text field, the type (Int, String or Float; String at first) and the **Get**
  button, which stores the value in `In[i]` converted to the chosen type (for Int and Float it checks that the
  value is a number);
- in the middle, the script box, already holding an example:

  ```html
  <script>
  $("#exe").click(function(){
     Out(0,In[0]+In[1]);
  });
  ```

  `In[i]` is input number `i`, and `Out(pos, val)` writes `val` into output number `pos`;
- on the right, the buttons **load** (runs the script: here too the closing `</script>` is needed, and the
  example lacks it), **show** (shows the loaded scripts) and **exe**, with the output fields below them.

To try the example: press Start to Code! with the initial values, type 2 and 3 into the two fields, choose Int
and press Get on each, add `</script>` at the end of the script, press load and then exe: 5 appears in the
output. With the String type you get 23. To go back to the start page, reload the page.

## How it is built

- A single file, `index.html`, with no server.
- The page rebuilds itself with `document.write()` at every step. The pieces of the form are kept in an array
  (`retBody`) with an index: undo and redo move the index.
- jQuery 1.3.2, from Google's CDN, is used only by the INPUT OUTPUT part.
- `.github/workflows/segreti.yml` is an automatic check (gitleaks) that no secrets end up in the repository.

## Author and license

Andrea Barbato. MIT License: see `LICENSE`.
