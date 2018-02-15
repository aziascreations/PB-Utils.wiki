This utility give you access to a couple of procedures that helps you with Strings in some cases.

## Procedures

<details>
	<summary><code>ExplodeStringToArray(Array a$(1), s$, delimiter$, cleanString.b=#True)</code></summary>
<p>&nbsp;&nbsp;<b>How it works:</b><br>
	&nbsp;&nbsp;&nbsp;&nbsp;Explodes a given String(s$) at every given delimiter(d$) and stores the String parts in a given pre-initialized Array(a$).</p>
	
<p>&nbsp;&nbsp;<b>Parameters:</b><br>
	&nbsp;&nbsp;&nbsp;&nbsp;<i>a$()</i> - The array that will contain the splitted String.<br>
	&nbsp;&nbsp;&nbsp;&nbsp;<i>s$</i> - A String that will be splitted.<br>
	&nbsp;&nbsp;&nbsp;&nbsp;<i>delimiter$</i> - The string delimiter to use to separate the fields. It can be a multi-characters delimiter<br>
	&nbsp;&nbsp;&nbsp;&nbsp;<i>cleanString.b</i> - [Removes delimiters that next to one another]</p>

<p>&nbsp;&nbsp;<b>Returns :</b><br>
	&nbsp;&nbsp;&nbsp;&nbsp;The amount of entries in the array.</p>
</details><br>

<details>
	<summary><code>IsNullOrEmpty(a$)</code></summary>
<p>&nbsp;&nbsp;<b>Parameters:</b><br>
	&nbsp;&nbsp;&nbsp;&nbsp;<i>a$</i> - A String that will be analysed.</p>

<p>&nbsp;&nbsp;<b>Returns :</b><br>
	&nbsp;&nbsp;&nbsp;&nbsp;A nonzero value if <i>a$</i> is equal to <i>#Null$</i>, has a length of 0 or is filled with spaces characters (0x20).</p>
</details><br>

<details>
	<summary><code>Format(text.s, *val1=0, ..., *val11=0)</code></summary>
<b>TEMP: This function isn't finished!</b>

<p>&nbsp;&nbsp;<b>How it works:</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;???</p>

<p>&nbsp;&nbsp;<b>Parameters:</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;text.s - ???<br>
&nbsp;&nbsp;&nbsp;&nbsp;*val1 - ???<br>
&nbsp;&nbsp;&nbsp;&nbsp;*val11 - ???<br></p>

<p>&nbsp;&nbsp;<b>Formatting:</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;???</p>

<p>&nbsp;&nbsp;<b>Returns:</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;The formatted String</p>
</details>

<br>

## Version History

### 1.3.0
&nbsp;&nbsp;● Added a placeholder function for <code>Format(...)</code>.<br>
&nbsp;&nbsp;● Added a string cleaner in <code>ExplodeStringToArray(...)</code>.<br>

### 1.1.0
&nbsp;&nbsp;● Added the <code>IsNullOrEmpty(...)</code> procedure.<br>
&nbsp;&nbsp;● Added unit tests.<br>

### 1.0.0 (Prior to using semantic versioning)
&nbsp;&nbsp;● Added the <code>ExplodeStringToArray(...)</code> procedure.<br>
