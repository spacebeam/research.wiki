<!-- WIKIDOC CONFIG
--filename lambda-fall.pdf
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


&mdash; Naum Gabo and Antoine Pevsner, 1920

We proclaim: For us, space and time are born today.  Space and time: the only forms where life is built, the only forms, therefore, where art should be erected.

States, political and economic systems, die under the push of the centuries: ideas crumble, but life is robust; it grows and cannot be ripped up, and time is continuous in life's true duration.  Who will show us more efficient forms?  Which great human will give us more solid foundations?  Which genius will conceive for us a legend more elating than the prosaic story that is called life?

The fulfillment of our perception of the world under the aspects of space and time: that is the only goal of our plastic creation.

And we do not measure our work by the yardstick of beauty, we do not weigh it on the scales of tenderness and feeling.  The plumb line in hand, the look accurate as a ruler, the mind rigid as a compass, we are building our works as the universe builds.  This is why, when we represent objects, we are tearing up the labels their owners gave them, everything that is accidental and local, leaving them with just their essence and their permanence, to bring out the rhythm of the forces that hide in them.

1. In painting, we repudiate color as a pictorial element.  Color is the idealized and optical face of the objects.  The exterior impression is superficial. Color is accidental and has nothing in common with the internal content of bodies.

We proclaim that the tone of bodies, that is, their material substance absorbing the light, is their sole pictorial reality.

2. We deny the line its graphic value. In the real life of the bodies, there is nothing graphic.  The line is only an accidental trace that humans leave on objects.  It has no connection to essential life and to the permanent structure of things. The line is a merely graphic, illustrative, decorative element.

We acknowledge the line only as the direction of static forces that are hidden in the objects, and of their rhythms.

3. We disown volume as a plastic form of space.  One cannot measure a liquid in inches.  Look at our real space: What is it if not a continuous depth?

We proclaim depth as the unique plastic form of space.

4. We disown, in sculpture, mass as a sculptural element.  Every engineer knows that the static forces of solids, their material resistance, are not a function of their mass.  Example: the rail, the buttress, the beam . . . But you sculptors of any trend and any nuance, you always cling to the old prejudice according to which it is impossible to free volume from mass.  Like this: We take four planes and we make of them the same volume that we would make with a mass of one hundred pounds.

We thus restore to sculpture the line as direction, which prejudice had stolen from it. This way, we affirm in sculpture depth, the unique form of space.

5. We repudiate: the millennial error inherited from Egyptian art: static rhythms seem as the sole elements of plastic creation.

We proclaim a new element in plastic arts: the kinetic rhythms, which are essential forms of our perception of real time . . .

Art is called upon to accompany man everywhere where his tireless life takes place and acts: at the workbench, at the office, at work, at rest, and at leisure; work days and holidays, at home and on the road, so that the flame of life does not go out in man.