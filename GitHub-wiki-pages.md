<img width="50px" height="50px" src="http://cdn.sstatic.net/Sites/stackoverflow/img/apple-touch-icon@2.png?v=73d79a89bded&a" style="width: 232px;" alt="stackoverflow alt <" title="Stack Overflow" > Stack-OverFlow :
[Editing Help](https://stackoverflow.com/editing-help#code)

-----

Wiki pages with Edit mode [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)  Cheat Sheet.
---
### Span Elements
---
#### Links
Markdown has two types of links: inline and reference. For both types of links, the text you want to display to the user is placed in square brackets.
 
1. inline: To create an inline link, create a set of parentheses immediately after the brackets and write your URL within the parentheses. like [GitHub](https://github.com/) external URL. (e.g., `[GitHub](https://github.com/)`).
2. reference: To create a reference link, use two sets of square brackets. [[my internal link to code|Code]] will link to the internal reference internal-ref. (e.g., `[[my internal link to code|Code]]`).


#### Code and Syntax Highlighting

Indented with **four spaces** like Stack-Overflow:

    The code get display in between pre-formatted tags.

**Fenced code blocks** with three back-ticks <code>```</code> then Markdown wraps code blocks in pre-formatted tags to preserve indentation in your code blocks.

if having more than Single line of code then use these three back-ticks otherwise, use single back-ticks <code>`</code> so that data get displays in code-formatted tags.

Fenced code blocks with three back-ticks are easier and only they support syntax highlighting.

<pre>
<code>```</code>javascript
var s = "JavaScript syntax highlighting";
alert(s);
<code>```</code>
</pre>
```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```
<pre>
<code>```</code>python
s = "Python syntax highlighting"
print s
<code>```</code>
</pre> 
```python
s = "Python syntax highlighting"
print s
```
<pre>
<code>```</code>html
&lt;!DOCTYPE html>
&lt;html&gt;
	&lt;body&gt;
		&lt;h1&gt;My First Heading&lt;/h1&gt;
		&lt;p&gt;My first paragraph.&lt;/p&gt;
	&lt;/body&gt;
&lt;/html&gt;
<code>```</code>

```css
<!-- CSS Syntax and Selectors: h1 « Selector { ( coloe « property : orange « value ) « declaration ; } -->
p {
    outline: blue solid 3px !important;
    text-align: center;
}
```
</pre>

```html
<!DOCTYPE html>
<html>
	<body>
		<h1>My First Heading</h1>
		<p>My first paragraph.</p>
	</body>
</html>
```

```css
p {
    outline: blue solid 3px !important;
    text-align: center;
}
```
<pre>
<code>```</code>sql
UPDATE skills AS s, (SELECT id as unique FROM skills WHERE type = 'Programming') AS p
SET s.type = 'Development' 
WHERE s.id = p.unique;
<code>```</code>
</pre>

```sql
UPDATE skills AS s, (SELECT id as unique FROM skills WHERE type = 'Programming') AS p
SET s.type = 'Development' 
WHERE s.id = p.unique;
```

<pre>
<code>```</code>
No language indicated, so no syntax highlighting. 
But let's throw in a <b>tag</b>.
<code>```</code>
</pre>
```
No language indicated, so no syntax highlighting. 
But let's throw in a <b>tag</b>.
```
#### Images
 if you want to link to an image at `https://github.com/unicorn.png` with the alternate text My Unicorn, you would write `![My Unicorn](https://github.com/unicorn.png)`.

```
Here's our logo (hover to see the title text):

Inline-style: 
![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")


Reference-style: 
![My Unicorn][logo]

[logo]: https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Sample Image Toggle Message"

HTML Code:
<img width="48px" src="https://github.com/favicon.ico" style="width: 232px;" alt="GIT HUB alt <" title="Tooltips message" >
```


| My Unicorn | Yashwanth | Stack Overflow |
| :---         |     :---:      |          ---: |
| <img width="232px" src="https://github.com/unicorn.png" style="width: 232px;" alt="My Unicorn alt <" title="Tooltips message" >   | ![YASH](https://avatars1.githubusercontent.com/u/17373064 "Yashwanth")     | <img width="232px" height="232px" src="http://cdn.sstatic.net/Sites/stackoverflow/img/apple-touch-icon@2.png?v=73d79a89bded&a" style="width: 232px;" alt="stackoverflow alt <" title="Stack Overflow" >    |

#### [Youtube videos](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#youtube-videos)
They can't be added directly but you can add an image with a link to the video like this:
```html
<a href="http://www.youtube.com/watch?feature=player_embedded&v=YOUTUBE_VIDEO_ID_HERE&feature=youtu.be&t=Future Time in sesonds" 
target="_blank"><img src="http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>

<!-- (OR) -->

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](http://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE)
```
<a href="http://www.youtube.com/watch?feature=player_embedded&v=aujzqboRO9Y&feature=youtu.be&t=444" target="_blank"><img src="http://img.youtube.com/vi/aujzqboRO9Y/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>

Or, in pure Markdown, but losing the image sizing and border:
```
[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](http://www.youtube.com/watch
?v=YOUTUBE_VIDEO_ID_HERE&feature=youtu.be&t=Future Time in sesonds)
```

#### [Tables](https://help.github.com/articles/organizing-information-with-tables/)

**Create table:** You can create tables with pipes <kbd>|</kbd> and hyphens <kbd>-</kbd>. Hyphens are used to create each column's header, while pipes separate each column. and You can **align text** to the left, right, or center of a column by including colons <kbd>:</kbd> to the left, right, or on both sides of the hyphens within the header row.

```
| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |
```
| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |

To include a pipe <kbd>\|</kbd> as content within your cell, use a <kbd>\\</kbd> before the pipe: ` | ` to ` \| `.

---
#### Basic writing and [formatting syntax](https://help.github.com/articles/basic-writing-and-formatting-syntax/)
---
##### Styling text

| Style | Syntax | Keyboard shortcut | Example | Output |
| :---         |     :---:      |     :---:     |     :---:     |          ---: |
| Bold | <kbd>** **</kbd> or <kbd>__ __</kbd> | command/control + b | <kbd>`**This is bold text**`</kbd> | **This is bold text** |
| Italic | <kbd>* *</kbd> or <kbd>_ _</kbd> | command/control + i | <kbd>`*This text is italicized*`</kbd> | *This text is italicized* |
| Strikethrough | <kbd>~~ ~~</kbd> |  | <kbd>`~~This was mistaken text~~`</kbd> | ~~This was mistaken text~~ |

#### Check Box data

```sh
- [x] Selected Data
- [ ] Non selected Data
- [ ] Non selected Data
```
- [x] Selected Data
- [ ] Non selected Data
- [ ] Non selected Data

#### [Raw Git](https://rawgit.com/)