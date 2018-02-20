This utility lets you localize your program easily by using predefined [locales] and some that can be loaded on the fly from external files.

## Procedures

<details open>
	<summary><code>GenerateUUID4()</code></summary>
<!--<p>&nbsp;&nbsp;<b>Parameters:</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;a$ - A String that will be analysed.</p>-->

<p>&nbsp;&nbsp;<b>Returns :</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;A UUID4-compliant String.</p>
</details><br>

<details open>
	<summary><code>IsUUID4Compliant(uuid4$)</code></summary>
<p>&nbsp;&nbsp;<b>Parameters:</b><br>
	&nbsp;&nbsp;&nbsp;&nbsp;<i>uuid4$</i> - A String that will be analysed.</p>

<p>&nbsp;&nbsp;<b>Returns :</b><br>
	&nbsp;&nbsp;&nbsp;&nbsp;A nonzero value if <i>uuid4$</i> matches the <i>#REGEX_ID_UUID4`</i> regex.</p>
</details>

<br>

## Additional Informations

When importing the utility for the first time in your code, it will automatically initialyze the regex.<br>
In case the [initilisation] fails, a message will be printed to the debugger and the program will end with the exit code corresponding to <code>#_ERR_REGEX_UUID4CreationFailure</code>.

<b>Global(s) used:</b><br>
&nbsp;&nbsp;● LocalizerOptions.b<!-- - A set of "bit flags" used to save the options given in the LoadLanguage(...) procedure.--><br>
&nbsp;&nbsp;● LanguageGroups.LanguageGroup()

<b>Constant(s) used:</b><br>
&nbsp;&nbsp;● <code>#LOCALIZER_DATASECTION_END</code><br>
&nbsp;&nbsp;● <code>#LOCALIZER_ERROR_STRING</code><br>
&nbsp;&nbsp;● <code>#LOCALIZER_DEFAULT_GROUP</code>

<b>Enumeration(s) used:</b><br>
&nbsp;&nbsp;● LocalizerOptions (Binary)

<b>Structure(s) used:</b><br>
&nbsp;&nbsp;● LanguageGroup

<br>

## Speed Tests
Since this utility was partially on unk's utility, here is a simple comparaison of the speed.
Keep in mind that this module isn't only taillored to one [format] so more calcutaions need to be made

Each test is done with 10000 loaded, 5000 of which are loaded from a DataSection, and an additional 5000 from an external file.<br>
That test is then done with keys whose length vary from 20 characters to 100 (reformulate this sentence...)
And each mode is also tested.
And with 100, 1000, 10000 entries
<table>
	<tr>
		<td>/</td>
		<td>Original</td>
		<td>This one</td>
	</tr>
	<tr>
		<td></td>
		<td></td>
		<td></td>
	</tr>
</table>

<!--Computer used to test the utilities:
	Toshiba Satellite ???
	OS: Windows 10 Home [update number]
	CPU: Intel I3-4005U [Quad] 1.70 GHz
	RAM: 8GB DDR?
	HDD used, no SSD were available
	Look the rest online if you are that interested.-->

## Version History

### 1.0.0 (0.x.x versions included)
&nbsp;&nbsp;● Finished and released the Localizer utility
&nbsp;&nbsp;● Added example lang files in locales/.

<br>

## Planned Features
* A export as file procedure.
