---
layout: post
title: "C++ Program to implement Virtual Class by using Multipath Inheritance"
date: 2017-07-22T22:31:00.001+05:30
tags:
  - "c++"
  - "Programming"
---

Issue the books to various members of library.<br />
– Member-Membername, Age, Address<br />
– Faculty (derived from member classs)- Department and integer type array for issuing books with upperlimit 10.<br />
– Student (derived from member class)- Class, Rollno and integer type array for issuing books with upperlimit 4.<br />
Daily Transaction (derived from Faculty and Student classes)- date of issue, date of return (calculated from date of issue as 15 days for students and 45 days for a faculty).<br />
<br />
#include <iostream .h=""></iostream><br />
#include <conio .h=""></conio><br />
#include <string .h=""></string><br />
#include <stdlib .h=""></stdlib><br />
#include <dos .h=""></dos><br />
<br />
class CDATE{<br />
&nbsp; &nbsp; private:<br />
&nbsp; &nbsp; &nbsp; &nbsp; int dd;<br />
&nbsp; &nbsp; &nbsp; &nbsp; int mm;<br />
&nbsp; &nbsp; &nbsp; &nbsp; int yy;<br />
&nbsp; &nbsp; public:<br />
&nbsp; &nbsp; &nbsp; &nbsp; struct date d;<br />
&nbsp; &nbsp; &nbsp; &nbsp; CDATE(){<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; getdate(&amp;d);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; dd = d.da_day;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; mm = d.da_mon;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; yy = d.da_year;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }<br />
&nbsp; &nbsp; &nbsp; &nbsp; CDATE(int d, int m, int y){<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; dd = d;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; mm = m;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; yy = y;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }<br />
&nbsp; &nbsp; };<br />
<br />
class CMember{<br />
&nbsp; &nbsp; protected:<br />
&nbsp; &nbsp; &nbsp; &nbsp; char m_name[20], m_add[30];<br />
&nbsp; &nbsp; &nbsp; &nbsp; int m_age;<br />
&nbsp; &nbsp; public:<br />
&nbsp; &nbsp; &nbsp; &nbsp; CMember(){}<br />
&nbsp; &nbsp; &nbsp; &nbsp; CMember(char *Mnam, char *Madd, int Mage){<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; strcpy(m_name, Mnam);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; strcpy(m_add, Madd);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; m_age = Mage;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }<br />
&nbsp; &nbsp; };<br />
<br />
class CFaculty : public virtual CMember{<br />
&nbsp; &nbsp; protected:<br />
&nbsp; &nbsp; &nbsp; &nbsp; char f_dept[20];<br />
&nbsp; &nbsp; &nbsp; &nbsp; int f_bk_issue;<br />
&nbsp; &nbsp; public:<br />
&nbsp; &nbsp; &nbsp; &nbsp; CFaculty(){}<br />
&nbsp; &nbsp; &nbsp; &nbsp; CFaculty(char *Fdept, int Fiss){<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; strcpy(f_dept, Fdept);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; f_bk_issue = Fiss;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }<br />
&nbsp; &nbsp; };<br />
<br />
class CStudent : public virtual CMember{<br />
&nbsp; &nbsp; protected:<br />
&nbsp; &nbsp; &nbsp; &nbsp; char s_clas[10];<br />
&nbsp; &nbsp; &nbsp; &nbsp; int s_roll, s_bk_issue;<br />
&nbsp; &nbsp; public:<br />
&nbsp; &nbsp; &nbsp; &nbsp; CStudent(){}<br />
&nbsp; &nbsp; &nbsp; &nbsp; CStudent(char *Sclas, int Sroll, int Siss){<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; strcpy(s_clas, Sclas);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; s_roll = Sroll;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; s_bk_issue = Siss;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }<br />
&nbsp; &nbsp; };<br />
<br />
class CTrans: public CFaculty , public CStudent{<br />
&nbsp; &nbsp; private:<br />
&nbsp; &nbsp; &nbsp; &nbsp; CDATE dt;<br />
&nbsp; &nbsp; &nbsp; &nbsp; int dayStu;<br />
&nbsp; &nbsp; &nbsp; &nbsp; int dayFac;<br />
&nbsp; &nbsp; &nbsp; &nbsp; char bk_name[20];<br />
&nbsp; &nbsp; public:<br />
&nbsp; &nbsp; &nbsp; &nbsp; CTrans(){<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; dayStu = 15;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; dayFac = 45;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }<br />
&nbsp; &nbsp; &nbsp; &nbsp; CTrans(char *Tnam, char *Tadd, int Tage, char *Tdept,<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; int Tiss, char *Tbk_nam, CDATE Tdoi)<br />
&nbsp; &nbsp; &nbsp; &nbsp; : CMember(Tnam, Tadd, Tage), CFaculty(Tdept, Tiss){<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; strcpy(bk_name, Tbk_nam);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; dt = Tdoi;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }<br />
&nbsp; &nbsp; &nbsp; &nbsp; CTrans(char *Tnam, char *Tadd, int Tage, char *Tclas,<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; int Troll, int Tiss, char *Tbk_nam, CDATE Tdoi)<br />
&nbsp; &nbsp; &nbsp; &nbsp; : CMember(Tnam, Tadd, Tage), CStudent(Tclas, Troll,<br />
Tiss){<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; strcpy(bk_name, Tbk_nam);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; dt = Tdoi;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }<br />
&nbsp; &nbsp; &nbsp; &nbsp; void Fac_Show(){<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Faculty Details";<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Name: "&lt;<m_name p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Address: "&lt;<m_add p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Age: "&lt;<m_age p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Department: "&lt;<f_dept p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Total Books to Issue: "&lt;<f_bk_issue p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Book name: "&lt;<bk_name p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }<br />
&nbsp; &nbsp; &nbsp; &nbsp; void Stu_Show(){<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Student Details";<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Name: "&lt;<m_name p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Address: "&lt;<m_add p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Age: "&lt;<m_age p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Class: "&lt;<s_clas p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Total Books to Issue: "&lt;<s_bk_issue p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Book name: "&lt;<bk_name p="">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }<br />
&nbsp; &nbsp; };<br />
<br />
void main(){<br />
&nbsp; &nbsp; int ch;<br />
&nbsp; &nbsp; char book_name[20];<br />
&nbsp; &nbsp; CTrans ObjLib;<br />
&nbsp; &nbsp; while(1){<br />
&nbsp; &nbsp; &nbsp; &nbsp; clrscr();<br />
&nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n LIBRARY MANAGEMANT";<br />
&nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n ~~~~~~~~~~~~~~~~~~";<br />
&nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n 1 -&gt; Issue Books to Faculty.";<br />
&nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n 2 -&gt; Issue Books to Student.";<br />
&nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n 3 -&gt; Show Details of Faculty.";<br />
&nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n 4 -&gt; Show Details of Student.";<br />
&nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n 5 -&gt; EXIT.";<br />
&nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Enter your choice: ";<br />
&nbsp; &nbsp; &nbsp; &nbsp; cin&gt;&gt;ch;<br />
&nbsp; &nbsp; &nbsp; &nbsp; switch(ch){<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; case 1:<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Enter Book Name: ";<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cin&gt;&gt;book_name;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; CDATE dt1(5, 10, 2004);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; CTrans Olib1("Manoj", "Dwarka", 23,<br />
"Computer", 15, book_name, dt1);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; break;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; case 2:<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cout&lt;&lt;"\n Enter Book Name: ";<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cin&gt;&gt;book_name;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; CDATE dt2(5, 10,2004);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; CTrans Olib2("Nitin", "Dwarka", 24, "MCA",<br />
&nbsp; &nbsp;214, 5, book_name, dt2);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; break;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; case 3:<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ObjLib.Fac_Show();<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; break;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; case 4:<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ObjLib.Stu_Show();<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; break;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; default:<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; exit(1);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; } // end of switch.<br />
&nbsp; &nbsp; &nbsp; &nbsp; getch();<br />
&nbsp; &nbsp; &nbsp; &nbsp; } // end of while.<br />
&nbsp; &nbsp; } // end of main.<br />
<br />
<br />
Output:<br />
<br />
LIBRARY MANAGEMANT: –<br />
~~~~~~~~~~~~~~~<br />
1 -&gt; Issue Books to Faculty.<br />
2 -&gt; Issue Books to Student.<br />
3 -&gt; Show Details of Faculty.<br />
4 -&gt; Show Details of Student.<br />
5 -&gt; EXIT.<br />
Enter your choice: 2<br />
<br />
Name: Manoj<br />
Address: Dwarka<br />
Age: 23<br />
Course: MCA<br />
Enter Book Name: c plus plus<br />
<br />
<br />
<br />
LIBRARY MANAGEMANT: –<br />
~~~~~~~~~~~~~~~<br />
1 -&gt; Issue Books to Faculty.<br />
2 -&gt; Issue Books to Student.<br />
3 -&gt; Show Details of Faculty.<br />
4 -&gt; Show Details of Student.<br />
5 -&gt; EXIT.<br />
Enter your choice: 4<br />
<br />
Student Details: –<br />
Name: Manoj<br />
Address: Dwarka<br />
Age: 23<br />
Course: MCA<br />
Total Books to Issue: 4<br />
Book name: CPP<br />
<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script></bk_name></s_bk_issue></s_clas></m_age></m_add></m_name></bk_name></f_bk_issue></f_dept></m_age></m_add></m_name>
