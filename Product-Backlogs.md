# Product Backlog
## Product Backlog 1

* 1 pagina file-upload met zeer simpele UI (drag en drop)
* Controle of juiste bestanden worden geupload (PPTX)
* 1-click-conversie -> Ondersteuning voor enkel PPTX
* Omzetting van eenvoudige elementen (bullet points, figuren, headers, footers, lijsten...)
* bijhouden van uploads en conversies (Logging)
* logging voorzien: belangrijkste gebeurtenissen uitschrijven met timestamp naar een bestand

De werking:
Gebruiker dropt een bestand in browser, server ontvangt bestand en controleert of het een ondersteund bestand is.
Server stuurt indien nodig het bestand door naar de convertor en deze antwoordt met een dummy webslide.

## Product Backlog 2 ##

* Nieuw code design van uitvoer van de converter, een meer modulair ontwerp. Voorzien van logische eenheden waarin er wijzigingen kunnen aangebracht worden in de datastructuur zoals automatisch herkennen van titels...
* Ondersteuning voor PDF Convertie
* Nieuwe webpagina voor fileupload gebruik makend van andere technologie (Zonder JSF)
* Fouten in de huidige HTML uitvoer oplossen (Nesting van lijsten, speciale karakters)
* Nieuw code design datastructuur van powerpoints en pdfs. Een uniforme manier om de informatie die een ppt voorstelt op te slaan.
* Uitbreiding logging, meer gedetailleerd
* Koppeling tussen de verschillende modules van het project -> website werkt samen met directoryguard en convertor

## Product Backlog 3 ##
* Speciale karakters bugfixen bij het converten van powerpoints
* Logica na HTML, cleanup van de gegenereerde html code (Strong tags, p tag in li tag)
* User interface moet lineaire interface zijn van boven naar onder (bovenaan upload, daaronder convert, daaronder download)
* Webpagina moet default naar 'shower' formaat converten
* Uitleg van uploadpagina op webpagina zetten A(Je kan .pdf en .pptx bestanden uploaden via drag en drop..)
* Download all knop (Wanneer je meerdere powerpoints upload en laat converten dat je ze allemaal met 1 knop download
* Instabox -> Powerpoint slepen in instabox, dit download direct een geconverteerde versie
* PDF conversie uitbreiden (tabellen,.. zelfde functies als pptx)