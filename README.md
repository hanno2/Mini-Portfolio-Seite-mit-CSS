# Projekt: Mini-Portfolio-Seite mit CSS

Dieses Projekt ist eine kleine Portfolio-Webseite, die moderne HTML5- und CSS-Konzepte demonstriert. Der Fokus liegt auf einer sauberen, semantischen Struktur und einem responsiven Layout, das sich an verschiedene Bildschirmgrößen anpasst.

## Funktionsbericht

Die Webseite wurde entwickelt, um die folgenden Kernkompetenzen der Webentwicklung zu zeigen:

### 1. Semantische HTML5-Struktur
Die `index.html` verwendet semantische Tags, um die Seitenstruktur klar und zugänglich zu gestalten:
- **`<header>`**: Enthält den Haupttitel der Seite.
- **`<nav>`**: Beherbergt die Hauptnavigation.
- **`<main>`**: Umfasst den Hauptinhalt, der in eine Seitenleiste (`<aside>`) und einen Hauptartikel (`<article>`) unterteilt ist.
- **`<footer>`**: Enthält den Copyright-Hinweis.

### 2. CSS-Box-Modell und Layout
- **Box-Modell**: Alle Hauptelemente (`header`, `nav`, `aside`, `article`, `footer`) verwenden `padding`, `margin` und `border`, um ihre Abmessungen und Abstände klar zu definieren und zu visualisieren.
- **Flexbox-Layout**: Der `main`-Container nutzt `display: flex`, um ein zweispaltiges Layout zu erzeugen, bei dem die `aside`- und `article`-Elemente nebeneinander angeordnet sind.

### 3. Positionierung
- **Sticky Header**: Der `header` ist mit `position: sticky` und `top: 0` fixiert, sodass er beim Scrollen am oberen Bildschirmrand sichtbar bleibt.
- **Floating Image**: Innerhalb des `article`-Bereichs wird ein Bild mit `float: right` positioniert, wodurch der Text elegant um das Bild fließt.
- **Fixed "Zurück nach oben"-Button**: Ein Button mit der ID `#to-top` ist mit `position: fixed` unten rechts platziert. Er bleibt an dieser Position, unabhängig vom Scroll-Verhalten, und ermöglicht eine schnelle Navigation zum Seitenanfang.

### 4. Responsive Design
Die Webseite ist vollständig responsiv. Eine Media Query in der `style.css` sorgt dafür, dass sich das Layout auf Bildschirmen mit einer Breite von weniger als 600 Pixeln anpasst:
- Das zweispaltige Layout von `main` wechselt zu einer einspaltigen Ansicht (`flex-direction: column`).
- Die horizontale Navigation im `nav`-Element wird zu einer vertikalen Liste.

## Dateistruktur
- **`index.html`**: Enthält die gesamte HTML-Struktur.
- **`style.css`**: Beinhaltet alle CSS-Regeln für das Styling und Layout.

Dieses Projekt dient als praktische Demonstration der grundlegenden und fortgeschrittenen CSS-Layout-Techniken und stellt sicher, dass die Webseite auf allen Geräten gut aussieht und funktioniert.
