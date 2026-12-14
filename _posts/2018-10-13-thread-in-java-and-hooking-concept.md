---
layout: post
title: "Thread in Java and Hooking concept"
date: 2018-10-13T21:50:00.000+05:30
tags:
  - "beginner programming"
  - "java"
  - "Programming"
---

<style type="text/css"> 		@page { margin: 2cm } 		td p { margin-bottom: 0cm; direction: ltr; color: #000000; text-align: left; orphans: 2; widows: 2 } 		td p.western { font-family: "Liberation Serif", serif; font-size: 12pt; so-language: en-IN } 		td p.cjk { font-family: "Liberation Serif"; font-size: 12pt; so-language: hi-IN } 		td p.ctl { font-family: "Liberation Serif"; font-size: 12pt } 		p { margin-bottom: 0.25cm; direction: ltr; color: #000000; line-height: 115%; text-align: left; orphans: 2; widows: 2 } 		p.western { font-family: "Liberation Serif", serif; font-size: 12pt; so-language: en-IN } 		p.cjk { font-family: "Liberation Serif"; font-size: 12pt; so-language: en-IN } 		p.ctl { font-family: "Liberation Serif"; font-size: 12pt } 		a.western:link { so-language: zxx } 		a.cjk:link { so-language: zxx } 		code.western { font-family: "Liberation Mono", serif } 		code.cjk { font-family: "Liberation Mono" } 		code.ctl { font-family: "Purisa" } 	</style>


<div class="western" style="margin-bottom: 0cm;">
<span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"><b>THREAD:</b></span></span></span></span></div>
<div class="western">
<br />
<br />

</div>
<div dir="ltr" id="Section19">
	<div class="western">
<span style="font-family: Liberation Serif, serif;">Thread 	is the lightweight Process(uses Shared Memory of application).</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">States:</span></div>
<div class="western">
<br />
<br />	</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Mansur, 	[01.10.18 09:35]</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Thread is a lightweight (uses the shared memory of application) process 	(program in execution in waiting state).</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Multiprogramming 	execution of more than one application (vlc and notepad execute at a 	time) </span> 	</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Multithreading executes more than one threads in a single application. (in NFS 4 	cars are executing at a time)</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">States 	of threads:</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">New 	state-&gt;ready .-&gt;running/waiting-&gt;dead state</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">To 	create thread:</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">1.Extending 	Thread Class</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">it 	contains start() method.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">2.BY 	implementing Runnable Interface .</span></div>
<div class="western">
<br />
<br />	</div>
<div class="western">
<br />
<br />	</div>
<div class="western">
<br />
<br />	</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Start 	() method is present in the Thread class. It is used to create 	Thread. Whenever the Start method of Thread class is called it registers the thread into Thread Scheduler and calls the run method.</span></div>
<div class="western" style="margin-left: 1.27cm;">
<span style="font-family: Liberation Serif, serif;"><span style="font-size: 16pt;"><b>Recommendation:</b></span></span></div>
<ul>
<li>
<div class="western">
<span style="font-family: Liberation Serif, serif;">we 		should not override start method in implementing class or extending 		class otherwise it will become normal method.</span></div>
</li>
<li>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Start 		method of thread class calls run method </span> 		</div>
</li>
</ul>
<div class="western">
<span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><b>Run 	method :</b></span></span></div>
<div class="western">
	<span style="font-family: Liberation Serif, serif;">it 	is available in runnable interface which is overriden by Thread 	class Run method.Run method is called by start method of Thread 	Class.</span></div>
<div class="western">
<br />
<br />	</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><b>:Recommendation:</b></span></span></div>
<div class="western">
<br />
<br />	</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">we 	should override the run method in our class to get the desired 	output of thread.</span></div>
</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">class Mythread extends Thread</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">{</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">	public void run ()</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">	{</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">		for(int i=0;i<10 font="" i=""></10></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">			System.out.println(i+" "+Thread.currentThread().getName());</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">	}</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">}</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">class A</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">{</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">	public static void main(String[] args) {</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">		Mythread t=new Mythread();</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">		t.start();</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">		for(int i=100;i<110 font="" i=""></110></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">			System.out.println(Thread.currentThread().getName()+i);</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">	}</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">}</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">the output of the thread is decided by the thread Scheduler based on the algorithms.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">1.Pre-emptive Algorithms.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">2.Time-Slicing Algorithms.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">On the basis of priority, the order of execution of the thread is decided.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Priority Varies from 1(MIN_PRIORITY) to 10(MAX_PRIORITY).</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">5 is NORM_PRIORITY. It is default priority of the main thread.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">All the thread started by the main thread will also have default priority 5.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Less priority means the execution of that thread will be later.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Whenever we override the start method, the thread will not be created.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Generally, we use Runnable interface to use Threading in Program because the interface has multiple inheritances allowed...if we extends Thread class then we will not be able to extends other class however if we use Interface we can still have other class and interface to extends or implements.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">class B</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">{</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">	public static void main(String[] args) {</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">		new Thread(new Thread(){public void run (){</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">			for(int i=0;i<10 font="" getname="" i="" system.out.println=""></10></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">			System.out.println("Hello java "+</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">getName());</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">		}}).start();</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">			new Thread(new Thread(){public void run (){</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">			for(int i=0;i<10 font="" getname="" i="" system.out.println=""></10></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">			System.out.println("Bye java "+getName());</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">		}}).start();</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">System.out.println("main "+Thread.currentThread());</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">	}</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">}</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><b>some methods of Thread class:</b></span></span></div>
<div class="western">
<span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"><b>setName():</b></span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"> to set the name of Thread. </span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"><b>Example : </b></span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN">t.setName(“Beast Thread”);</span></span></span></span></div>
<div class="western">
<span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"><b>getName():</b></span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"> to get the Thread name.</span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"><b>Example: </b></span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"> t.getnName();</span></span></span></span></div>
<div class="western">
<span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"><b>setPriority(int ):</b></span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"> to set the priority of the thread.</span></span></span></span></div>
<div class="western">
<span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"><b>getPriority() : </b></span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN">get the priorirty of the Thread. </span></span></span></span>
</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><b>Daemon Thread :</b></span></span></div>
<ul>
<li>
<div class="western">
	<span style="font-family: Liberation Serif, serif;">this 	process are those process which run in background.</span></div>
</li>
<li>
<div class="western">
	 <span style="font-family: Liberation Serif, serif;">daemon thread stops if main thread stops.</span></div>
</li>
</ul>
<div class="western">
<span style="font-family: Liberation Serif, serif;">The function of Daemon Thread:</span></div>
<div class="western">
<span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"><b>setDaemon(boolean):</b></span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"> it is used to make the normal thread a Daemon.</span></span></span></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Ex: st.etDaemon(true); will make the thread&nbsp; as a daemon thread.</span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>class demon extends Thread</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>{ </i></span></span></span>
</div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>	public void run ()</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>	{</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		for (int i=0;i<20 i=""></20></i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>			System.out.println("user defined Thread with deamon enabled "+i);</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		try{</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>			Thread.sleep(1);</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		catch(InterruptedException e)</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		{</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>			e.printStackTrace();</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>	}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>class B </i></span></span></span>
</div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>{</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>	public static void main(String[] args) {</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		demon t=new demon();</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		t.setDaemon(true);// now the program terminates of the main thread stops.</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>//t.setDaemon(false); it will make the thread t to full run.</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		t.start();</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		for (int i=0;i<10 i=""></10></i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>			System.out.println("Main thread "+i);</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>	}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>}</i></span></span></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">_____________________________some Excpetion related methods_________________________</span></div>
<div class="western">
<span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"><b>toString() : </b></span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN">when we call toString the exception type and reason also comes.</span></span></span></span></div>
<div class="western">
<span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"><b>getmessage():</b></span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN">gives the exception only,it prints only the message part of the output printed by the object.</span></span></span></span></div>
<div class="western">
<span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"><b>printStackTrace() : </b></span></span></span></span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN">gives the whole Stack Trace of Exception.</span></span></span></span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">By default, printStackTrace is called in the case of Exception.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western" style="border-bottom: 1pt solid rgb(0, 0, 0); border-left: none; border-right: none; border-top: none; padding: 0cm 0cm 0.07cm;">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
Hook thread<span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"> will be executed just before the termination of the JVM normally or abnormally.</span></span></span></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Hook thread used to have the cleanup code.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Creating Hook thread:</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Runtime.getRuntime().addShutdownHook(Thread obj);</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Example:</span></div>
<div class="western">
<br />
<br />

</div>
<table cellpadding="0" cellspacing="0" style="width: 643px;">
	<colgroup><col width="643"></col> 	</colgroup><tbody>
<tr>
		<td style="border: none; padding: 0cm;" width="643">			<div class="western">
<span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;"> 			</span></span><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="color: #006699;"><span style="font-family: Consolas, serif;"><b><span style="background: #ffffff;">class</span></b></span></span></span></code><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;"> 			</span></span></span><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">ShutDownHook
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">{
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;&nbsp;</span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="color: #006699;"><span style="font-family: Consolas, serif;"><b><span style="background: #ffffff;">public</span></b></span></span></span></code><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;"> 			</span></span></span><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="color: #006699;"><span style="font-family: Consolas, serif;"><b><span style="background: #ffffff;">static</span></b></span></span></span></code><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;"> 			</span></span></span><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="color: #006699;"><span style="font-family: Consolas, serif;"><b><span style="background: #ffffff;">void</span></b></span></span></span></code><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;"> 			</span></span></span><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">main(String[]
			args) </span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;&nbsp;</span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">{
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;</span></span></code><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;</span></span></div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;&nbsp;&nbsp;&nbsp;</span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">Runtime.getRuntime().addShutdownHook(</span></span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="color: #006699;"><span style="font-family: Consolas, serif;"><b><span style="background: #ffffff;">new</span></b></span></span></span></code><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;"> 			</span></span></span><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">Thread()
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;&nbsp;&nbsp;&nbsp;</span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">{
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="color: #006699;"><span style="font-family: Consolas, serif;"><b><span style="background: #ffffff;">public</span></b></span></span></span></code><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;"> 			</span></span></span><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="color: #006699;"><span style="font-family: Consolas, serif;"><b><span style="background: #ffffff;">void</span></b></span></span></span></code><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;"> 			</span></span></span><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">run()
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">{
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">System.out.println(</span></span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="color: blue;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">"Shutdown
			Hook is running !"</span></span></span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">);
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">}
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;&nbsp;&nbsp;&nbsp;</span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">});
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;&nbsp;&nbsp;&nbsp;</span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">System.out.println(</span></span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="color: blue;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">"Application
			Terminating ..."</span></span></span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">);
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="background: #ffffff;">&nbsp;&nbsp;</span></span></code><code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">}
			</span></span></span></code> 			</div>
<div class="western">
<code class="western"><span style="font-variant-east-asian: normal; font-variant-numeric: normal;"><span style="font-family: Consolas, serif;"><span style="background: #ffffff;">}
			</span></span></span></code> 			</div>
</td>
	</tr>
</tbody></table>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>class demon extends Thread</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>{ </i></span></span></span>
</div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>	public void run ()</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>	{</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		for (int i=0;i<20 i=""></20></i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>			System.out.println("user defined Thread with deamon enabled "+i);</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		try{</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>			Thread.sleep(1);</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		catch(InterruptedException e)</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		{</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>			e.printStackTrace();</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>	}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>class B </i></span></span></span>
</div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>{</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>	public static void main(String[] args) {</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		demon t=new demon();</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		t.setDaemon(true);</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		t.start();</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		for (int i=0;i<10 i=""></10></i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>			System.out.println("Main thread "+i);</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		Runtime.getRuntime().addShutdownHook(new Thread(){</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>			public void run(){			System.out.println("shuttind down");</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>		}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>	});</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>}</i></span></span></span></div>
<div class="western">
<span style="color: #ce181e;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><i>}</i></span></span></span></div>
<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script> <!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>
