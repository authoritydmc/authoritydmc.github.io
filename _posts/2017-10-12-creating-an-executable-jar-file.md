---
layout: post
title: "Creating an Executable Jar File"
date: 2017-10-12T15:29:00.001+05:30
tags:
  - "all"
  - "java"
  - "Programming"
---

<table style="width: 640px;"><tbody>
<tr><td><h3>
Creating a jar File in&nbsp;<i>Eclipse</i></h3>
In&nbsp;<i>Eclipse</i>&nbsp;Help contents, expand "Java development user guide" ==&gt; "Tasks" ==&gt; "Creating JAR files."&nbsp; Follow the instructions for "Creating a new JAR file" or "Creating a new runnable JAR file."The&nbsp;<code>JAR&nbsp;File</code>&nbsp;and&nbsp;<code>Runnable&nbsp;JAR&nbsp;File</code>&nbsp;commands are for some reason located under the&nbsp;<code>File</code>menu: click on&nbsp;<code>Export...</code>&nbsp;and expand the&nbsp;<code>Java</code>&nbsp;node.<br />
<h3>
Creating a jar File in&nbsp;<i>JCreator</i></h3>
You can configure a "tool" that will automate the jar creation process.&nbsp; You only need to do it once.<ol>
<li>Click on&nbsp;<code>Configure/Options</code>.</li>
<li>Click on&nbsp;<code>Tools</code>&nbsp;in the left column.</li>
<li>Click&nbsp;<code>New</code>, and choose&nbsp;<code>Create&nbsp;Jar&nbsp;file</code>.</li>
<li>Click on the newly created entry&nbsp;<code>Create&nbsp;Jar&nbsp;File</code>&nbsp;in the left column under&nbsp;<code>Tools</code>.</li>
<li>Edit the middle line labeled&nbsp;<code>Arguments:</code>&nbsp;it should have<pre>cvfm $[PrjName].jar manifest.txt *.class</pre>
</li>
<li>Click OK.</li>
</ol>
Now set up a project for your program, create a manifest file&nbsp;<code>manifest.txt</code>&nbsp;or copy and edit an existing one.&nbsp; Place&nbsp;<code>manifest.txt</code>&nbsp;in the same folder where the&nbsp;<code>.class</code>&nbsp;files go.&nbsp; Under&nbsp;<code>View/Toolbars</code>&nbsp;check the&nbsp;<code>Tools</code>&nbsp;toolbar.&nbsp; Click on the corresponding tool button or press&nbsp;<code>Ctrl-1</code>(or&nbsp;<code>Ctrl-<i>n</i></code>&nbsp;if this is the&nbsp;<i>n</i>-th tool) to run the&nbsp;<code>Create&nbsp;Jar&nbsp;File</code>&nbsp;tool.<br />
With&nbsp;<i>Windows Explorer</i>, go to the jar file that you just created and double click on it to run.<br />
<h3>
Creating a jar File in&nbsp;<i>Command Prompt</i></h3>
<ol>
<li>Start&nbsp;<i>Command Prompt</i>.</li>
<li>Navigate to the folder that holds your class files:<pre>C:\&gt;cd \mywork</pre>
</li>
<li>Set path to include JDK’s bin.&nbsp; For example:<pre>C:\mywork&gt; path c:\Program Files\Java\jdk1.7.0_25\bin;%path%</pre>
</li>
<li>Compile your class(es):<pre>C:\mywork&gt; javac *.java</pre>
</li>
<li>Create a manifest file and your jar file:<pre>C:\mywork&gt; echo Main-Class: Craps &gt;manifest.txt</pre>
<pre>C:\mywork&gt; jar cvfm Craps.jar manifest.txt *.class</pre>
or<pre>C:\mywork&gt; jar cvfe Craps.jar Craps *.class</pre>
</li>
<li>Test your jar:<pre>C:\mywork&gt; Craps.jar</pre>
or<pre>C:\mywork&gt; java -jar Craps.jar</pre>
</li>
</ol>
</td></tr>
</tbody></table>
<address>
<div align="right">
Skylight Publishing</div>
</address>
<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>
