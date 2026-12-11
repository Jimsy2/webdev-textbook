---
title: HTML Grundkurs
order: 30
---
Wir werden HTML in der aktuellen Version verwenden. Die wichtigsten HTML-Tags (Links, Bilder,
Tabellen, Formulare) werden Sie bald auswendig können. Alle Details können Sie im Internet
nachschlagen.

HTML wurde in den vergangenen Jahrzehnten stetig weiterentwickelt. Die Version 5 wurde im
Jahr 2014 veröffentlicht. Danach gab es noch HTML 5.1 (2016) und 5.2 (2017) als W3C-Empfehlungen –
spätestens seit 2019 ist „HTML Living Standard“ (ohne neue Versionsnummer) maßgeblich. 


In den Jahren davor wurde auch XHTML neben HTML verwendet. Das X von XHTML
steht für eXtensible (erweiterbar). Die Dateien haben dabei weiterhin die
Endung `.htm` oder `.html` (nur sehr selten `.xhtm` oder `.xhtml`). Im Unterschied zu HTML war
XHTML strenger in der Schreibweise. Im Web finden Sie sowohl Tutorials zu HTML als
auch zu XHTML – lassen Sie sich davon nicht verwirren und lernen
Sie HTML5 bzw. den neuesten HTML Living Standard.


Arbeitsablauf
-------------

Der Arbeitsablauf beim Erstellen von HTML-Code folgt klassisch diesen Schritten:

 1. Code im Editor eintippen
 2. Abspeichern
 3. Zum Browser wechseln
 4. Neu laden, das Ergebnis betrachten
 5. Wenn nicht zufrieden mit dem Ergebnis (meistens), zurück zu 1.

Es gibt verschiedene Online-Tools, um HTML auszuprobieren:

 - [WebMaker](https://webmaker.app) – Code-Editor für HTML, CSS, JavaScript
 - [Slowparse](https://mozilla.github.io/slowparse/) – hilft, Fehler zu finden (unterstützt kein modernes CSS)


Zeichensatz
-----------

HTML-Dateien bestehen aus reinem Text, in unserem Fall entweder aus Text in der Zeichenkodierung
ISO 8859-1 (Latin-1) oder UTF-8. Mit Latin-1 ist man auf das
lateinische Alphabet mit westeuropäischen Sonderzeichen beschränkt – man kann
im selben Dokument nicht auch griechische, hebräische, arabische oder japanische
Zeichen darstellen.
Latin-15 hat Latin-1 als Vorlage. Dort wurde unter anderem der Code des selten benutzten `¤` 
(`&#xA4;`) dem damals neuen Euro-Währungszeichen `€` zugewiesen. Die Notwendigkeit Zeichen aus der 
Codiertabelle zu entfernen, um neue aufnehmen zu können, zeigt die engen Grenzen alter 8-Bit-Zeichensätze.
Mit UTF-8 bleiben die Codes für die Zeichen immer gleich und man hat Codepunkte für fast alle 
Zeichen der Welt zur Verfügung. Deswegen sollte man UTF-8 bevorzugen.

![](images/vscodeutf8.webp)

So sieht das in Visual Studio Code aus, wenn alles gut läuft:
VS Code erkennt, dass die Datei als UTF-8 gespeichert werden soll,
was mit dem im HTML-Code angegebenen `charset` übereinstimmt.



Sonderzeichen
-------------

Sonderzeichen lassen sich in HTML über „Character Entities“ einfügen. 
Einige davon haben Namen in der Form `&name;` (wie z.B. `&euro;`), andere sind
nur über die Nummer ihres Unicode-Codepunkt zu erreichen (z.B. das große Ess-Zett).

Da `<` den Beginn eines Tags markiert muss es so gut wie immer durch die entsprechende 
Entity ersetzt werden, wenn es als normales Zeichen behandelt werden soll. Auch für andere Zeichen kann eine Ersetzungen erforderlich sein:

| Zeichen | HTML-Entity |
|:-------:|:-----------:|
| &lt;    | &amp;lt;    |
| &gt;    | &amp;gt;    |
| &amp;   | &amp;amp;   |
| "       | &amp;quot;  |
| '       | &amp;apos;  |

<!-- {: class="table table-condensed table-bordered" style="width:auto"} -->


Folgende Character Entities sind ein Erbe aus der Zeit vor UTF-8. Mit UTF-8 sollte man einfach die Umlaute und das scharfe ß direkt verwenden:

| Zeichen | HTML-Entity |
|:-------:|:-----------:|
| ä       | &amp;auml;  |
| Ä       | &amp;Auml;  |
| ö       | &amp;ouml;  |
| Ö       | &amp;Ouml;  |
| ü       | &amp;uuml;  |
| Ü       | &amp;Uuml;  |
| ß       | &amp;szlig; |
| ẞ       | &amp;#7838; |

<!-- {: class="table table-condensed table-bordered" style="width:auto"} -->


HTML-Elemente und Tags
----------------------

Zur Strukturierung von Texten (und anderen Objekten) werden HTML-Tags verwendet.

0. HTML-Elemente werden durch Tags begrenzt (umklammert).
1. Tags beginnen mit einem Kleiner-als-Zeichen und enden mit einem Größer-als-Zeichen,
   die das Tag samt Attributen wie spitzen Klammern umschließen. Z. B. `<title>`
2. Es gibt leere Elemente ohne End-Tag, z. B. `<br>`, `<img>`, `<meta>`,
   die kein schließendes Tag haben.
4. Die meisten Elemente haben jedoch ein *Anfangs-Tag* und ein *End-Tag*. Das *End-Tag* unterscheidet sich nur durch
   einen Schrägstrich vom Anfangs-Tag.  Z. B. `<p>` Anfang und Ende `</p>`.
   Das Ganze ist ein HTML-Element. Im Beispiel ein Absatz (engl. *paragraph*). 
5. Nur für XHTML mussten „alleinstehende“ Tags mit einem Schrägstrich am Ende
   geschrieben werden:  `<br />`. Das Leerzeichen vor dem Schrägstrich erhöhte dabei die Erkennung 
   durch ältere  Webbrowser. In HTML5 schreibt man diesen Tag (wieder) als `<br>`.
6. In XHTML wurden Tags und Attribute immer klein geschrieben, bei HTML wird die Groß-/Kleinschreibung 
   im Tag-Namen nicht unterschieden.


Whitespace
----------

Sogenannte „Whitespace Character“ – das sind Leerzeichen, Tabulatoren und Zeilenumbrüche 
werden vom Browser nicht 1:1 wie eingegeben dargestellt, sondern zusammengefasst, wenn
es mehrere hintereinander sind oder ignoriert, wenn sie sich am Anfang oder Ende eines
Elementes befinden. 
Ob Sie also in Ihren Text ein Leerzeichen oder 7 Leerzeilen einfügen macht keinen
Unterschied (gar kein Leerzeichen oder ein Leerzeichen macht schon einen Unterschied).
Die folgenden beiden Elemente sind also äquivalent:

```html
    <p>Halli       Hallo</p>
    <p>
    Halli
    Hallo
    </p>
```
***Beispiel: Zeilenumbrüche und Leerzeichen - die Darstellung beider p-Elemente ist identisch***

Zeilenumbruch
-------------

Nur die Tags beeinflussen die Darstellung der Webseite. Sie müssen den Tag
 `<br>` verwenden um einen Zeilenumbruch  auf der Webseite zu erzwingen
– dies ist aber nur selten sinnvoll, da der Browser einen automatischen Zeilenumbruch
durchführt, um den Text im vorhandenen Platz optimal darzustellen.

Attribute
---------

Manche Tags können Attribute enthalten. Ein Beispiel ist der Tag `<img>` (von Image), der ein
Bild in die Seite einfügt. Die wichtigsten Attribute von
`<img>` sind `src` (von Source = Quelle), `alt` (Alternative
Darstellung, Ersatztext), und `loading`.

* `loading="eager"` - das Bild wird auf jeden Fall sofort geladen
* `loading="lazy"` - das Bild wird erst geladen, wenn es in den sichtbaren Bereich scrollt

```html
<img src="neu.svg" alt="Das ist neu!" loading="lazy">
```

Es ist egal, in welcher Reihenfolge Sie die Attribute schreiben.

Der Wert eines Attributes wird in Anführungszeichen geschrieben.
Wenn man keine Anführungszeichen schreibt (nicht erlaubt in XHTML), endet der Wert beim nächsten Leerzeichen
oder beim Ende des Tags:

```html
<img alt="Das ist neu!" src=neu.svg>
<img
  src="neu.svg"
  alt="Das ist Neu!">
```

ACHTUNG! Ein häufiger Fehler ist es, das zweite Anführungszeichen zu vergessen.

```html
  <img alt="Das ist neu!" src="neu.svg width=400>
  Hier wäre noch Text
  <strong>aber er wird jetzt nicht mehr angezeigt!</strong>
```


Kompatibilität
--------------

Jeder Browser (egal ob Chrome, Firefox, Safari, Microsoft Internet Explorer, Opera,...) kann
jedes HTML-Dokument darstellen. Mit jedem Editor (egal ob Notepad, Vim, WebStorm, VS Code,... ) 
kann jedes HTML-Dokument bearbeitet werden.

So soll das Web funktionieren.

Probleme mit nicht kompatiblen Seiten kann man auf [webcompat](https://webcompat.com/) melden.



### Unbekannte Attribute

Neue oder unbekannte Attribute, die ein Browser nicht erkennt, werden nicht beanstandet – es gibt **keine Fehlermeldungen**!

Das Attribut `bli`, welches nicht zu HTML gehört, also kein Browser kennt, wird wie andere
unbekannte Attribute einfach ignoriert.


```html
<img  alt="Das ist Neu!"
    bli="bla, blo"
    src="neu.svg"
    >
```

### Unbekannte Tags


Wenn das W3C in HTML Version 21 beispielsweise den neuen Tag `<jump>` (hüpfenden Text)
einführen würde, können Sie diesen Tag auf Ihrer Webseite verwenden. Der Text würde
jedoch nur in den neuesten Versionen der Browser (die schon die Version 21 kennen)
hüpfend dargestellt. In älteren Browsern wird der Tag &lt;jump&gt; ignoriert:

***Neuer Tag in neuem Browser, Interpretation in altem Browser***

```html
<p>Dies ist meine erste
<jump>supercoole</jump>
Webseite!!!! </p>

<p>Dies ist meine erste
supercoole
Webseite!!!!</p>
```



Text formatieren
----------------

Die in diesem Kapitel gezeigten Tags finden Sie auch
auf der [Demo Seite](anhang/text.html).


Wir unterscheiden zwischen HTML-Tags die Blöcke definieren, und solchen die das nicht tun,
genannt "inline" Tags.
Blockbildende Tags beanspruchen immer einen rechteckigen Bereich bei der Ausgabe, inline
Tags tun das nicht.

<blockquote style="background-color:#ddd">
Ich bin ein blockbildender Tag, nämlich ein Paragraph P.
I am a block level element - p for paragraph.  Ich bin ein blockbildender Tag, nämlich ein Paragraph P. I am a block level element - p for paragraph. <em style="color:crimson">Und ein em
in der Mitte. And some inline content  right here.</em> Ich bin ein blockbildender Tag, nämlich ein Paragraph P.
I am a block level element - p for paragraph.
</blockquote>

<blockquote style="background-color:#ddd">Ich bin ein blockbildender Tag, nämlich ein Paragraph P. I am a block level element - p for paragraph. <em style="color:crimson">Und ein em
in der Mitte. And some inline content  right here.</em> Ich bin ein blockbildender Tag, nämlich ein Paragraph P.
I am a block level element - p for paragraph.
</blockquote>


In diesem Beispiel sieht man drei Absätze (blockbildende p-Tags, grau eingefärbt), die
jeweils einen em-Tag (inline-tag, rot eingefärbt) enthalten.
Die inline-Tags werden je nach Platzbedarf umgebrochen und auf mehrere Zeilen verteilt.
Die blockbildenden Tags bleiben immer Rechtecke.

### Blockbildende Tags für Text

Der Inhalt eines Absatzes (Paragraph) `p` wird
je nach Schriftgröße und vorhandenem Platz neu umgebrochen.
Der Zeilenumbruch ist also nicht Aufgabe des Autors, der Autorin,
sondern des Webbrowsers.

***Normaler Fließ-Text***

```html
<p>Text text text, text text. Text
text text, text text. Text text
text, text text. Text und text text,
text text. </p>
```

In folgendem Beispiel wird mit dem Attribut `style` ein bisschen CSS verwendet.
CSS ist für die Darstellung von
HTML zuständig. Hier wird der Text im Absatz zentriert.

***Zentrierter Text***

```html
<p style="text-align:center;">Text
Zentrierter text text, text text. Text text
text, text text. Zentrierter text text text,
text text. Text und text text, text
text. </p>
```

Überschriften werden für die Strukturierung des Textes verwendet,
mehr als 3 Ebenen braucht man selten:

***Überschriften***

```html
<h1>Überschriftstext</h1>
<h2>Überschriftstext</h2>
<h3>Überschriftstext</h3>
```

Der `nav` Tag dient zur Auszeichnung von
Navigations-Menüs. Achtung: dieser Tag hat erst mal
keine sichtbare Wirkung.

***Bereich mit Navigations-Menü, Links***

```html
<nav>
   <a href="index.html">Home</a>
   ....
</nav>
```

Auch die folgenden drei Tags haben keine sichtbare Wirkung,
sondern dienen erst mal nur zu Strukturierung des Dokuments.

***Weitere Tags zur Strukturierung der Seite***

```html
<header> .... </header>
<footer> .... </footer>
<aside> .... </aside>
```

Für umfangreiche Zitate gibt es einen blockbildenden Tag:

***Block-Zitat (eingerückt)***

```html
<blockquote>Alle meine Entchen<br>
schwimmen auf dem See</blockquote>
```

### Nicht-Blockbildende Tags für Text

Diese müssen Sie innerhalb eines Blocks verwenden. Diese Formate werden unterschieden
in logische und physische Elemente.

Die logischen Tags geben die genaue Darstellung nicht vor.

***inline Tags zum formatieren von Text***

```html
Eine <strong>sehr wichtige</strong> Sache     (stark betont, meist fett)
und eine <em>interessante</em> Sache.         (betont, meist kursiv)
```

Physische Tags geben die genaue Darstellung vor und sollten zu Zeiten von XHTML möglichst nicht 
mehr verwendet werden. Seit HTML5 hat man einigen einst rein funktionalen Elementen einfach eine 
Bedeutung zugewiesen. In den browsern haben sie aber weiterhin ihre traditionalle Formatierung. 
Diese können mittels Stylesheets-Regeln geändert werden. Sie werden diese Tag vor allem in alten 
Dokumenten häufig finden:

***vormals geächtete Tags zur Auszeichnung von Text***

`<B>`  (bold) war für <b>Fettschrift</b> und steht jetzt für <b>Schlüsselwörter/Produktnamen</b>.                      
`<I>` (italic) war für <i>Schrägschrift</i> und steht jetzt für <i>Fachbegriffe, Fremdwörter oder Gedanken</i>.                   

***Nicht mehr verwenden ...***
```
<font face="Arial">Text</font>   (VERALTET!)
<font color="red">rot</font>     (VERALTET!)
```

Heute verwendet man CSS im `style`-Attribut statt dessen.  Das lernen wir später.


Bilder und Bildformate
----------------------

Bilder werden in separaten Dateien gespeichert, in der HTML-Datei erfolgt nur ein Verweis
auf die Datei des Bildes. Als Attribut `src` im `img`-Tag können Sie eine
absolute oder relative URL angeben:

***Bilder***

```html
<img src="https://www.google.at/intl/de_at/images/logo.svg" alt="Google">
<img src="neu.svg">
<img src="10prozent.svg" alt="jetzt 10% verbilligt!">
    (mit Ersatztext, weil das Bild wichtige Information enthält)
<img src="zierleiste.svg" alt="">
    (ohne Ersatztext, weil das Bild zur Dekoration dient)
<img src="neu.svg" style="float:left;" alt="neu">
    (Bild nach links, Text fließt rechts vorbei)
```

Für Blinde, Suchmaschinen, Browser die keine Bilder darstellen können, u.s.w. gibt man für
jedes Bild einen Alternativtext (Attribut `alt`) an. Mit den Entwicklertools 
moderner Webbrowser kann man testen wie die Seite mit Alt-Texten statt Bildern aussieht.
Abbildung 10 zeigt die Verwendung dieses Features am Beispiel eines Wetterberichts.

![Abbildung 10: Wetterbericht mit Bildern und ohne Bilder (nur ALT-Texte)](images/wetter-alt.webp)

Als Datenformate für <img>-Bilder werden von Browsern ein Vektor-Format und viele Raster-Formate unterstützt:

### SVG

![Beispiel für ein SVG Bild: rechteck und kreis](images/example-svg.svg)

Vektor-Format, das Bild kann beliebig groß oder klein dargestellt werden. Sehr beliebt für Icons, siehe auch [Icon Search](https://iconsear.ch/)


### GIF

![Beispiel für ein gif Bild: Animation](images/example-gif.gif)

(Bild: Internet Meme, Quelle unbekannt)

Das gif format ist sehr eingeschränkt: Es kann nur eine 
Palette von 255 Farben plus einer Transparenz-Farbe (kein Alpha). Ein „animiertes
Gif“ enthält mehrere Bilder, die der Reihe nach angezeigt werden.

Heute werden statt des animierten gifs Videos verwendet, damit erreicht
man eine kleinere Dateigrößen.
Wurde früher für Bilder mit klaren Kanten, einfärbigen Flächen, wenigen
Farben verwendet, z. B. Comics, Logos.  Das macht man heute mit SVG.
So bleiben nur die animierten gifs als Anwendungfall, und selbst durch
animierte png oder durch Video ersetzt.

### APNG (Animated PNG)

Animated PNG ist Ersatz für animated GIF. Technisch wird APNG heute von allen großen 
Webbrowsern unterstützt und bietet gegenüber GIF große Vorteile: 24-Bit-Farben und echte 
Teiltransparenz (8-Bit-Alpha-Kanal), während Programme ohne APNG-Unterstützung einfach 
das erste Bild als normales PNG anzeigen.
Allerdings haben Formate wie WebP und AVIF eine effizientere Kompression und werden 
besser oder vergleichbar gut von Browsern unterstützt.

![Beispiel für ein animiertes png Bild: Animation](images/example-apng.apng)


### JPG, WEBP, AVIF

![Beispiel für ein jpg Bild: verschiedene Kompression](images/example-jpg.jpg)

(Bild von [Michael Gäbler und AzaToth](https://commons.wikimedia.org/wiki/File:Felis_silvestris_silvestris_small_gradual_decrease_of_quality.png), CC-SA)

Millionen von Farben, variable Kompression, keine Transparenz.
Besonders geeignet für Bilder mit Farbverläufen, z. B. Fotos.

In Wirklichkeit würde man die Kompressionsrate nicht so extrem hoch
setzen wie im linken Drittel des Bildes.

Die Variante "progressive jpg" macht die Wartezeit beim Laden des Bildes 
bei langsamer Internetverbindung interessanter, indem die Darstellung mit 
dem Ladefortschritt immer detaillierter wird.

JPEG/JFIF verliert zunehmend an Relevanz. Stattdessen werden WEBP oder AVIF verwendet.
Sie haben die gleichen Stärken wie JPG, komprimieren aber besser
und können auch Alpha-Kanal und Animation.

### PNG

![Beispiel für ein PNG Bild: Würfel mit Alpha-Transparnz](images/example-png.webp)

(Bild von [Ed g2s](https://commons.wikimedia.org/wiki/File:PNG_transparency_demonstration_1.png), CC-SA)
Weniger Kompression als JPG, aber Alpha-Transparenz.


### Weitere Formate

Es gibt noch viele weitere Bildformate die im Web benutzt werden können - mit etwas Aufwand.
Aber für den Anfang reichen svg, jpg und png aus. Diese Formate werden sicher von allen
Browsern unterstützt.

Ziel ist es, ein Format auszuwählen, bei dem das Bild wenig an Qualität verliert, und die
Dateigröße möglichst gering ist.

Weitere Arten Bilder zu erstellen werden wir später genauer betrachten: Mit
responsive images kann man verschieden große Bilder für verschiedene
Ausgabegeräte anbieten. Mit dem
canvas-Tag und Javascript kann man Bilder zeichnen.


Links
-----

Als Attribut href  des Link  können Sie eine absolute oder relative
URL angeben:

***Links***

```html
Link zu Webseite (absolute URL)
    <a href="http://cnn.com">zu CNN</a>
Link zu Webseite im selben Ordner (relative URL)
    <a href="seite2.htm">mehr</a>
Link zu E-Mail Adresse
    <a href="mailto:aa@bb.cc">Mail</a>
Bild als Link
    <a href="seite2.htm"><img src="mehr.svg" alt="zur Seite 2"></a>
```

Gesamt-Struktur einer Webseite
------------------------------

Eine HTML Seite hat ein Grundgerüst   aus
`DOCTYPE`, `html`, `head` und `body`. Der erste Tag ist der `DOCTYPE`. Es folgt der `html`-Tag. Innerhalb des `html`-Tags gibt es erst
einen `head` und dann einen `body`-Tag.
Hier am Beispiel von HTML5:

***Grundgerüst eines HTML5 Dokuments***

```html
<!DOCTYPE HTML>
<html>
<head>
    <meta charset="utf-8">
    <title>Eine Webseite</title>
</head>
<body>
    Hier die Tags, die Sie schon kennen
</body>
</html>
```

Achtung: Es kann nur einen head und einen body geben, keine Wiederholungen!


Bei XHTML ist das Grundgerüst etwas komplizierter. Der meta-Tag für die Auswahl des
Charactersets darf nicht in der vereinfachten HTML5-Schreibweise angegeben werden.

***Grundgerüst eines XHTML Dokuments***

```html
<!DOCTYPE html
     PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
     "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>Eine Webseite</title>
</head>
<body>
     Hier die Tags, die Sie schon kennen.
</body>
</html>
```

Achtung: es kann nur einen head und einen body geben, keine Wiederholungen!


Listen
------

Listen werden mit zwei verschachtelten Tags
gebaut: der li-Tag für den einzelnen Listen-Punkt, und der ol- oder ul-Tag für die gesamte
Liste.

```html
    <ul>
        <li>Punkt</li>
        <li>Punkt</li>
    </ul>

    <ol>
      <li>eins</li>
      <li>zwei</li>
      <li>drei</li>
    </ol>
```

Tabellen
--------

Um eine Tabelle zu erzeugen
müssen Sie die Tags `table`, `tr` (Table Row = Tabellenzeile) und `td` (Table Data)
richtig ineinander verschachteln

```html
    <table style="border-collapse:collapse;">
      <tr>
        <td>Freitag</td>
        <td>Samstag</td>
        <td>Sonntag</td>
      </tr>
      <tr>
        <td>lernen</td>
        <td>lernen</td>
        <td>lange schlafen</td>
      </tr>
    </table>
```

Der Rahmen der Tabelle ist normalerweise unsichtbar, mit einer Zeile CSS wird er hier auf
sichtbar geschaltet.

```html
    <style>td {  border:2px #ddd solid; padding: 5px; }</style>
```

HTML-Tabellen wurden früher in Webseiten für das Layout der
Seite verwendet, diese Tabellenlayouts sind noch auf älteren Webseiten zu
finden.  Dazu noch ein Literaturhinweis:

[http://shouldiusetablesforlayout.com/](https://shouldiusetablesforlayout.com/)


Moderne Webseiten werden mit CSS-Layouts gestaltet.
Heute verwendet man Tabellen wirklich nur noch zur Darstellung von Tabellen.


Weitere Quellen
---------------

* [Characters, Symbols and the Unicode Miracle](https://www.youtube.com/watch?v=MijmeoH9LT4) YouTube Video von Computerphile
* [utf-8](https://de.wikipedia.org/wiki/UTF-8) in der deutschen Wikipedia
