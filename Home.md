<!-- WIKIDOC CONFIG
--filename fall-lambda.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 6
--footer-spacing 10
--footer-right [page]
WIKIDOC CONFIG -->

<!-- WIKIDOC HTMLHEAD
<html>
 <head>
  <STYLE type='text/css'>
	html { font-family: Verdana, Geneva, sans-serif; font-size: 13px; }
	.covertitle { padding-top: 40%; text-align: right; font-size: 40px; }
	.generated { font-size: 12px; }

	table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%; border: 1px solid #ccc; }
	tr td:first-child { border-right: 1px solid #ccc; width: 2.5cm !important;  }
	table tr:first-child { background-color: #ddd; }
	table td { font-family: Verdana,Geneva,sans-serif; font-size: 8pt; vertical-align: top; padding: 5px; }

	h1 { page-break-before: always; font-size: 26.6px; }
	h2 { margin-top: 3ex; font-size: 20px; }
	h3 { margin-top: 3ex; 13.3px}

	.breakbefore { page-break-before: always; }
	.wiki_only { display: none; }
  </STYLE>
 </head>
 <body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
 </body>
</html>
WIKIDOC HTMLFOOT -->

<!-- the following WIKIDOC comments are optional -->

<!-- WIKIDOC COVER
<div class='covertitle'>Sector F Lambda Complex<br><span class='generated'>The fall of lambda calculus ###_WIKIDOC_GENDATE_###</span></div>
WIKIDOC COVER -->

<!-- WIKIDOC TOCXSL
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="2.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:outline="http://wkhtmltopdf.org/outline"
                xmlns="http://www.w3.org/1999/xhtml">
  <xsl:output doctype-public="-//W3C//DTD XHTML 1.0 Strict//EN"
              doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"
              indent="yes" />
  <xsl:template match="outline:outline">
    <html>
      <head>
        <title>Contents</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <style>
          h1 {
            text-align: left;
            font-size: 26.6px;
            font-family: verdana;
          }
          div {border-bottom: 1px dashed rgb(200,200,200);}
          span {float: right;}
          li {list-style: none;}
          ul {
            font-size: 13px;
            font-family: verdana;
          }
          ul ul {font-size: 85%; }
          ul {padding-left: 0em; }
          ul ul {padding-left: 1em;}
          a {text-decoration:none; color: black;}
          ul.toplevel li { margin-bottom: 1em;  }
          ul.sublevels li { margin-bottom: 0em;  }
          ul li:last-child { margin-bottom: 1em; }
        </style>
      </head>
      <body>
        <h1>Contents</h1>
        <ul class="toplevel"><xsl:apply-templates select="outline:item/outline:item"/></ul>
      </body>
    </html>
  </xsl:template>
  <xsl:template match="outline:item">
     <li>
      <xsl:if test="(@title!='') and (@title!='Contents')">
        <div>
          <a>
            <xsl:if test="@link">
              <xsl:attribute name="href"><xsl:value-of select="@link"/></xsl:attribute>
            </xsl:if>
            <xsl:if test="@backLink">
              <xsl:attribute name="name"><xsl:value-of select="@backLink"/></xsl:attribute>
            </xsl:if>
            <xsl:value-of select="@title" /> 
          </a>
          <span> <xsl:value-of select="@page" /> </span>
        </div>
      </xsl:if>
      <ul class="sublevels">
        <xsl:comment>added to prevent self-closing tags in QtXmlPatterns</xsl:comment>
        <xsl:apply-templates select="outline:item"/>
      </ul>
    </li>
  </xsl:template>
</xsl:stylesheet>
WIKIDOC TOCXSL -->

<!-- end of wikidoc config section -->
<!-- WIKIDOC PDFONLY
<h1>Preface</h1>
WIKIDOC PDFONLY -->

"Don't be afraid of talking nonsense! But you must pay attention to your nonsense." &mdash; Ludwig Wittgenstein

This  bits will perhaps only be understood by those who have themselves already thought the thoughts which are expressed in it, or similar thoughts. It is therefore not a text-book. Its objective would be attained if it afforded pleasure to one who read it with understanding.

How far my efforts agree with those of other hackers I will not decide. Indeed what I have here makes no claim to novelty in points or details; and therefore I give no sources, because it is indifferent to me whether what I have thought has already been thought before me by another.

I will only mention the great works of Robert Virding I owe in large measure the stimulation of my thoughts. On the other hand the truth of the thoughts communicated here seems to me inconsistent and robust in the face of continually pervasive inconsistencies. And if I am not mistaken in this, then the value of this work consists in the fact that it shows how little has been done to solve this problems.

One of the factors that make the life of self-regulating systems difficult at times is that they have blind spots where elements working with them are incapable of understanding what is going on.

No natural language is entirely complete or self-sufficient. The same is true of systems and, in fact, has been since "language" is vital to the transmission of information in a system; but the inconsistency, problem, bug, will join and crash the party in multiple ways.

To cope with these "blind spots" we have to make use of another vocabulary or system outside the one in which the doubt exists. By going to another means of communication, such as finding a picture. 

The strategy in these solutions is the same. The incompleteness of the system or language is compensated for by resorting to something outside of the system, by using another language or another system.

If this bits have value it consists in that thoughts are expressed in it, and this value will be the greater the better the thoughts are expressed. 

I have not embellished with swelling or magnificent words, nor stuffed with rounded periods, nor with any extrinsic allurements or adornments whatever, with which so many are accustomed to embellish their works; for I have wished either that no honor should be given it, or else that the truth of the matter and the weightiness of the theme shall make it acceptable. 

Here I am conscious that I have fallen short of the possible. My powers are insufficient to cope with the task, may others come and do it better.