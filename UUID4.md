This utility lets you easily generate and verify UUID4-compliant strings.

### Links:
<a href="https://github.com/aziascreations/PB-Utils/blob/master/UUID4.pb" title="Code">
	<img src="./img/ico-pb2.png" alt="Simple code">
</a>
&nbsp;&nbsp;
<a href="https://github.com/aziascreations/PB-Utils/blob/master/Module/UUID4.pbi" title="Module">
	<img src="./img/ico-module.png" alt="Module">
</a>

## Procedures

<details open>
	<summary><code>GenerateUUID4()</code></summary>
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
In case the [initilisation] fails, a message will be printed to the debugger and the program will end with the exit code corresponding to <code>#ERR_REGEX_UUID4CreationFailure</code>.

<b>Constant(s) used:</b><br>
&nbsp;&nbsp;● <code>#REGEX_UUID4</code>

<b>Enumeration(s) used:</b><br>
&nbsp;&nbsp;● Regex<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⚬ <code>#REGEX_ID_UUID4</code><br>
&nbsp;&nbsp;● ErrorCode<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⚬ <code>#ERR_REGEX_UUID4CreationFailure</code>

<br>

## Version History

### 1.1.0
&nbsp;&nbsp;● Changed the <code>#_ERR_REGEX_UUID4CreationFailure</code> constant to <code>#ERR_REGEX_UUID4CreationFailure</code>.<br>
&nbsp;&nbsp;● Changed the <code>#_REGEX_UUID4</code> constant to <code>#REGEX_UUID4</code>.<br>
&nbsp;&nbsp;● Made the utility compaptible with EnableExplicit again.<br>
&nbsp;&nbsp;● Made a module version of the utility.<br>
&nbsp;&nbsp;● Deleted the Logger version of the utility.

### 1.0.2
&nbsp;&nbsp;● Added folding characters and section titles<br>
&nbsp;&nbsp;● Implemented the [Unit Testing](Unit-Test) utility.<br>
&nbsp;&nbsp;● Deprecated the Logger version of the utility.

### 1.0.1
&nbsp;&nbsp;● Added a basic test.<br>
&nbsp;&nbsp;● Added a version that uses the [Logger](Logger) utility.<br>

### 1.0.0 (Prior to using semantic versioning)
&nbsp;&nbsp;● Created UUID4.pb and UUID4-Lite.pb<br>
&nbsp;&nbsp;● Deleted UUID4-Lite.pb

<br>

## Planned Features
* A byte[] version of the generate ?
