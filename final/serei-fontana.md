# Battaglia Navale – Schermate finali

## Descrizione

In questo progetto ho creato le due schermate che si vedono alla fine della partita:

- la schermata **"HAI VINTO !"**
- la schermata **"HAI PERSO !"**

## Struttura dei file

```
progetto/
├── pagina vittoria (HTML)
├── pagina sconfitta (HTML)
├── style.css
└── immagini/
    ├── Sea scene.svg
    └── Sea scene lost.svg
```

## HTML

Ogni pagina è fatta così:

1. un **titolo**
2. due **statistiche** (punti e navi affondate)
3. due **bottoni** (RIGIOCA e MENU)
4. un'**immagine** del mare

### Titolo

```html
<h1 class="headline">HAI VINTO !</h1>
```

### Statistiche

```html
<div class="stat">
  <p class="stat-numero" id="pguadagnati">28</p>
  <p class="stat-label">Punti guadagnati</p>
</div>
```

### Bottoni

```html
<button id="rigiocabutton">RIGIOCA</button>
<button id="menubutton">MENU</button>
```

### Immagine

```html
<img src="./immagini/Sea scene.svg" />
```

## Differenze tra le due pagine

|                | Vittoria      | Sconfitta          |
| -------------- | ------------- | ------------------ |
| Titolo         | HAI VINTO !   | HAI PERSO !        |
| Punti          | 28            | 12                 |
| Navi affondate | 5 su 5        | 2 su 5             |
| Immagine       | Sea scene.svg | Sea scene lost.svg |

## CSS

### Sfondo

```css
main {
  background: linear-gradient(to bottom, #0b1f3a, #17406f);
}
```

### Titolo

```css
h1 {
  color: #ffb703;
  font-family: "Jaini", system-ui;
  font-size: 122px;
}
```

### Centrare gli elementi

```css
#main-section {
  display: flex;
  flex-direction: column;
  align-items: center;
}
```

### Bottoni

- **RIGIOCA**: sfondo giallo `#ffb703`
- **MENU**: sfondo trasparente con bordo `#5f82ab`

### Responsive

```css
@media (max-width: 733px) {
  .ship-container img {
    height: max(275px);
  }
}
```

## Font

- **Jaini** → titolo
- **Roboto** → testo

## Da migliorare

- collegare i bottoni con JavaScript
- togliere i bordi rossi
