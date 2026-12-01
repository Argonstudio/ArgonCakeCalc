# ArgonCakeCalc

[English](README.md) · [Русский](README.ru.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Norsk bokmål](README.nb.md) · [Español](README.es.md) · [Italiano](README.it.md) · [简体中文](README.zh.md) · [日本語](README.ja.md)

**Kennen Sie Ihre tatsächlichen Kosten, bevor Sie einem Kunden einen Preis nennen.**

> **Live-Demo:** [ArgonCakeCalc](https://argonstudio.github.io/ArgonCakeCalc/)
> **Lizenzzahlung:** [Lava.top](https://app.lava.top/products/fb5da3ad-1643-4d75-94ee-6698831ec056)

ArgonCakeCalc ist ein Kalkulationsprogramm für Konditoren. Erstellen Sie Rezepte, pflegen Sie Zutaten- und Materiallisten, stellen Sie fertige Produkte zusammen – auch mehrstöckige Torten mit visueller Vorschau – und berechnen Sie Kosten und Gewinn. Rezepte und fertige Produkte können als PDF exportiert werden.

Sie bestimmen den Lizenzbetrag selbst. Der Mindestpreis für eine unbefristete Lizenz beträgt **5 USD**. Sie können die vollständige Anwendung vor dem Kauf kostenlos herunterladen und testen. Weitere Informationen finden Sie im Abschnitt [Lizenz, Testphase und Zahlung](#lizenz-testphase-und-zahlung).

Es sind keine Registrierung, kein Abonnement und keine Cloud-Datenbank erforderlich. Ihre Rezepte und Preise bleiben im Browser auf Ihrem Gerät. Die Anwendung läuft lokal, ohne Installation und ohne Internetverbindung.

## Schnellstart

Die Anwendung besteht aus einer einzigen HTML-Datei. Eine Installation ist nicht erforderlich.

1. Öffnen Sie das [ArgonCakeCalc-Repository auf GitHub](https://github.com/Argonstudio/ArgonCakeCalc) und wechseln Sie zur Datei [`ArgonCakeCalc.html`](ArgonCakeCalc.html).
2. Klicken Sie auf der Dateiseite auf das Download-Symbol (**Download raw file**) und speichern Sie die Datei in einem Ordner, in dem sie dauerhaft bleiben soll.
3. Öffnen Sie die gespeicherte Datei in einem aktuellen Browser auf Ihrem Computer, Tablet oder Smartphone.

Die Datei enthält die Anwendung, alle Übersetzungen der Benutzeroberfläche, die Formatvorlagen und die für den PDF-Export benötigten Schriftarten. Nach dem Herunterladen funktioniert sie auch ohne Internetverbindung.

Sie möchten nichts herunterladen? Öffnen Sie die [ArgonCakeCalc-Website](https://argonstudio.github.io/ArgonCakeCalc/shop/). Unter einer stabilen HTTPS-Adresse kann sich die Anwendung nach dem ersten Laden ebenfalls auf die Offline-Nutzung vorbereiten.

Die Benutzeroberfläche öffnet sich auf Englisch. In der Anwendung können Sie direkt zwischen Russisch, Französisch, Deutsch, Norwegisch (Bokmål), Spanisch, Italienisch, vereinfachtem Chinesisch und Japanisch wechseln.

Für Entwickler: Das Programm kann angepasst und neu erstellt werden. Weitere Informationen finden Sie in [DEVELOPMENT.md](DEVELOPMENT.md) (nur auf Englisch). Ein KI-Programmierassistent kann Sie beim Erkunden des Codes und bei Änderungen unterstützen.

> [!WARNING]
> **Ihre Daten werden im Browser gespeichert, nicht in der HTML-Datei.** Wenn Sie die Datei verschieben oder umbenennen, den Browser wechseln, Browserdaten löschen oder den privaten Modus verwenden, können Sie den Zugriff auf Ihre Rezepte und Preise verlieren. Bewahren Sie die Datei am selben Ort auf, öffnen Sie sie immer im selben Browser und exportieren Sie regelmäßig eine JSON-Sicherung.

## Funktionen der Anwendung

- **Materialien.** Verwalten Sie Zutaten, Dekorationen, Verpackungen und Verbrauchsmaterialien. Erfassen Sie Packungspreis und -menge, Einheit, Kategorie und bei Bedarf die Dichte. Gramm, Kilogramm, Milliliter und Liter werden unterstützt. Masse und Volumen werden nur bei bekannter Dichte umgerechnet; Stückzahlen werden nicht automatisch in Gewicht umgerechnet.
- **Rezepte und Komponenten.** Erstellen Sie Rezepte mit Ausbeute, Verlusten, Anleitung und Zutatenpositionen. Eine Komponente kann ein Material oder ein anderes Rezept sein. Verschachtelte Rezepte werden in Ausgangsmaterialien aufgelöst; gleiche Komponenten werden in der Einkaufsliste zusammengefasst. Preisänderungen bei Materialien aktualisieren abhängige Rezepte und Produkte.
- **Produkt-Builder.** Stellen Sie Produkte aus Böden, Füllungen, Cremes, Tränken, Glasuren, Dekorationen und Verpackungen zusammen. Speichern Sie Produkte, duplizieren Sie sie als Vorlagen und vergleichen Sie Verkaufspreise.
- **Gesamtkosten.** Berücksichtigen Sie Arbeit, Strom, Lieferung, Verpackung, sonstige Kosten und eine Verlustreserve. Legen Sie Aufschlag, Zielmarge und bei Bedarf einen Mindestgewinn fest. In den Kosten wird nur der tatsächlich verwendete Verpackungsanteil berücksichtigt.
- **Skalierung.** Berechnen Sie Rezepte für eine gewünschte Ausbeute oder für Durchmesser und Höhe einer runden Torte neu. Zutaten können proportional, nach Fläche, unverändert oder auf ganze Stücke gerundet angepasst werden. Die Tortengeometrie ist eine Hilfsschätzung und keine technische Berechnung von Stabilität oder Lebensmittelsicherheit.
- **PDF, Einkaufsliste und Sicherung.** Exportieren Sie ein PDF mit Zutaten, Rohstoffen, Anleitung, Kosten, empfohlenem Preis und Abmessungen. Laden Sie eine Einkaufsliste herunter und speichern Sie eine vollständige JSON-Sicherung.

## Erste Kalkulation

Beim ersten Start können Sie mit einem leeren Arbeitsbereich oder mit einer fiktiven Demo beginnen. Die Demo zeigt den Arbeitsablauf; ihre Preise sind jedoch Beispielwerte und entsprechen nicht den tatsächlichen Marktpreisen.

1. Tragen Sie Ihre tatsächlichen Einkaufspreise ein.
2. Erstellen Sie ein Rezept und geben Sie Ausbeute und Verluste an.
3. Stellen Sie ein Produkt zusammen und legen Sie Abmessungen oder Portionszahl fest.
4. Fügen Sie Arbeitszeit, Strom, Verpackung und sonstige Kosten hinzu.
5. Vergleichen Sie den Verkaufspreis nach Aufschlag und nach Zielmarge.
6. Exportieren Sie ein PDF und eine Einkaufsliste und speichern Sie anschließend eine JSON-Sicherung.

## Preisberechnung

- Ausbeute nach Verlusten = eingegebene Ausbeute × verbleibender Prozentsatz nach Verlusten.
- Preis mit Aufschlag = Gesamtkosten × (1 + Aufschlag % ÷ 100).
- Preis nach Zielmarge = Gesamtkosten ÷ (1 − Marge % ÷ 100).
- Der empfohlene Preis wird entsprechend der Genauigkeit der ausgewählten Währung aufgerundet.
- Zwischenergebnisse werden nicht vorzeitig gerundet.
- Verschachtelte Rezepte werden in die Mengen der Ausgangsmaterialien aufgelöst.
- Auf der Einkaufsliste werden Packungen aufgerundet; in den Kosten wird nur der tatsächlich verbrauchte Anteil berücksichtigt.
- Die Auswahl einer Währung ändert nur Währungssymbol und Genauigkeit. Eine Umrechnung anhand von Wechselkursen findet nicht statt.

Formeln und Annahmen sind in den [Berechnungsregeln](docs/CALCULATIONS.md) beschrieben.

## Ihre Daten und Sicherungskopien

Materialien, Rezepte, Produkte und Einstellungen werden in der IndexedDB des Browsers gespeichert – getrennt für jede Website-Adresse oder jeden Dateispeicherort. Die Sprache der Benutzeroberfläche wird in einer kleinen lokalen Einstellung gespeichert. Es gibt kein Konto, keine Analysefunktionen, keine verborgene Cloud-Synchronisierung und keine serverseitige Rezeptdatenbank. Ohne Ihre Aktion werden keine Daten übertragen.

Exportieren Sie regelmäßig JSON-Sicherungen und unbedingt, bevor Sie die HTML-Datei verschieben oder umbenennen. Das Löschen von Browserdaten, privates Surfen, eine geänderte Website-Adresse, das Verschieben der Datei oder der Verlust des Geräts können den Zugriff auf die lokale Datenbank verhindern. Für die regelmäßige Nutzung ist eine stabile HTTPS-Adresse zuverlässiger. Dauerhafte Speicherung im Browser ersetzt keine Sicherungskopie.

## Einschränkungen

PDF-Dateien werden auf Ihrem Gerät erstellt, ohne Druckdialog und ohne Übertragung an einen Server. Lateinische, kyrillische, chinesische und japanische Schriftzeichen werden unterstützt. Die chinesischen und japanischen Schriftarten vergrößern die Anwendungsdatei. Nicht unterstützte Emojis und seltene Zeichen können in PDFs als `?` erscheinen.

Die Anwendung bietet keine Lagerverwaltung, kein Steuermodul, keine Wechselkursumrechnung, keine Auftragsverwaltung, keine Cloud-Konten, keine Synchronisierung zwischen Geräten und keine technische Berechnung der strukturellen Tortensicherheit. Prüfen Sie die Ergebnisse selbst, bevor Sie sie in der Produktion oder bei der Preisangabe für Kunden verwenden.

## Lizenz, Testphase und Zahlung

ArgonCakeCalc wird unter der **ArgonCakeCalc Commercial Source-Available License, Version 1.1** veröffentlicht. Der Quellcode ist öffentlich einsehbar, doch die öffentliche Verfügbarkeit erlaubt nicht, veränderte Versionen an Dritte weiterzugeben, zu übertragen oder zu veröffentlichen. Für den persönlichen Gebrauch dürfen Sie das Programm anpassen.

Vor der Zahlung können Sie die vollständige Anwendung **einen (1) Monat** lang kostenlos herunterladen und nutzen, um die Funktionen und die Eignung für Ihre Aufgaben zu prüfen. Die Anwendung ist sofort verfügbar; ein Aktivierungsschlüssel oder eine Kontobestätigung ist nicht erforderlich.

Nach erfolgreicher Zahlung gilt die nicht ausschließliche Lizenz sofort als erteilt. Sie bestimmen den Lizenzbetrag selbst, beginnend bei **5 USD**. Der Zahlungsanbieter kann den Betrag in einer anderen Währung anzeigen. Prüfen Sie den angezeigten Betrag vor der Bestätigung.

Der gewählte Betrag gilt als bewusst gewählt und wird nicht allein deshalb erstattet, weil Sie Ihre Meinung ändern oder das Programm nicht mehr nutzen möchten. Nach Erteilung der Lizenz wird eine Rückerstattung nur bei einer doppelten Abbuchung, einem technischen Fehler des Zahlungssystems oder in einem anderen gesetzlich ausdrücklich vorgesehenen Fall geprüft. Senden Sie Ihre Anfrage an `voit.ne@gmail.com` und geben Sie Zahlungsdatum, Betrag, E-Mail-Adresse des Zahlenden und die von Lava.top bereitgestellte Zahlungsreferenz an.

Die Anwendung wird **„WIE BESEHEN“ (AS IS)** bereitgestellt. Der Entwickler garantiert nicht, dass sie bestimmte Erwartungen, Geschäftsprozesse oder den vom Nutzer vorgesehenen Zweck erfüllt, und haftet im gesetzlich maximal zulässigen Umfang nicht für Schäden an Unternehmen, Umsatz, Gewinn, Daten, Ruf oder Geschäftsvorgängen. Der Nutzer ist selbst dafür verantwortlich, die Anwendung zu prüfen und ihre Eignung zu beurteilen.

Lesen Sie [LICENSE](LICENSE), [NOTICE](NOTICE), [ADDITIONAL_TERMS.md](ADDITIONAL_TERMS.md) und die [Lizenzen der Drittanbieter-Komponenten](THIRD_PARTY.md).

## Verkäufer und Support

- **Verkäufer / Rechteinhaber:** Ivan Voitkov
- **Softwareprodukt:** ArgonCakeCalc
- **Zahlungszweck:** Einräumung eines nicht ausschließlichen Nutzungsrechts an der Software im Rahmen einer kommerziellen Lizenz
- **Support und Anfragen:** `voit.ne@gmail.com`
- **Zahlungsseite:** [Lava.top](https://app.lava.top/products/fb5da3ad-1643-4d75-94ee-6698831ec056)
- **Dienst-Website:** https://argonstudio.github.io/ArgonCakeCalc/shop/

Die Zahlung ist eine Lizenzgebühr und keine Spende. Die Zahlungsseite wird von Lava.top bereitgestellt; die vollständigen Bedingungen stehen in [LICENSE](LICENSE).

## Autor

**Ivan Voitkov** · [Website des Autors](https://argon-studio.ru/) · [GitHub](https://github.com/Argonstudio) · [Projekt-Repository](https://github.com/Argonstudio/ArgonCakeCalc)

ChatGPT (OpenAI) ist Mitautor. Mein Dank gilt den Entwicklern dieses bemerkenswerten Werkzeugs.
