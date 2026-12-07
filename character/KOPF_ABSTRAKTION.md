# ESTEFANIO 2.0 – Abstraktion des Porzellankopfs

Basis: `referenz/v2_porzellan_studio.png`. Körper, Anzug, Accessoires, Frisur und weißes Studio stimmen.
**Problem:** Das Gesicht ist zu menschlich: echte Nase, Wangen, Lippen, leichter Hautton. Er könnte ein echter Mensch mit Make-up sein.
**Ziel:** ein Kopf, den niemand mit einem echten Menschen verwechselt. Der Rest bleibt exakt gleich.

---

## Die 4 Richtungen

| | Richtung | Idee | Warum es passt |
|---|---|---|---|
| **A** | **El Liso** (Empfehlung) | Glattes, gesichtsloses Porzellan-Oval. Keine Augen, kein Mund, keine Anatomie, nur ein Hauch von Nasenrücken. Darauf nur Brauen, Schnauzer und Brille. | Genau die Logik von 1.0: Brauen + Schnauzer = Gesicht. Maximale Wiedererkennung, maximal abstrakt, funktioniert als Logo und Emoji. |
| **B** | **El Facetado** | Gesicht aus scharfen, flachen Facetten wie ein geschliffener Edelstein. | Geld und Diamanten; sehr modern, Licht spielt auf jeder Facette. |
| **C** | **El Cubista** | Gesicht aus verschobenen, überlappenden Porzellanflächen im Geist der spanischen kubistischen Skulptur (Nase im Profil, Gesicht frontal, leicht asymmetrisch). | Der spanischste Weg; kunstvoll, einzigartig, sofort „Figur“. |
| **D** | **El Azulejo** | Gesicht aus winzigen, elfenbeinfarbenen Porzellanfliesen mit feinen Fugen, wie ein ungemustertes Azulejo-Mosaik. | Spanisches Handwerk; wirkt wie „verpixelt in echt“ (Brücke zu El Buscado). |

---

## Edit-Prompt für ChatGPT

Das Studio-Bild (`referenz/v2_porzellan_studio.png`) anhängen, den Basis-Prompt einfügen und **einen** der Kopf-Blöcke an der markierten Stelle einsetzen.

### Basis

```
Use the attached image as the base and keep EVERYTHING exactly the same: the body, the pose, the
navy pinstripe three-piece suit, the pale blue shirt, the brown tie, the pocket square, the cognac
gloves, the gold watch, the signet ring, the cufflinks, the brown double-monk shoes, the Cartier-style
sunglasses, the short black lacquer curls with the taper fade, the porcelain ears, the white studio
background, the lighting and the framing.

Change ONLY the face. Right now it looks too much like a real human face; it must become abstract and
sculptural, so that nobody could ever mistake him for a real person:

[KOPF-BLOCK HIER EINFÜGEN]

The porcelain stays warm ivory, satin-matte, with no skin tone, no blush and no make-up look. He must
still feel alive, young and cocky through his posture and the tilt of his head, not dead and not like a
mannequin. Photorealistic, like a real photograph of a real porcelain sculpture.
```

### Kopf-Block A – El Liso (Empfehlung)

```
The face becomes a completely smooth, featureless oval surface of warm ivory porcelain, like a
modernist sculpture: no eyes, no eyelids, no nostrils, no lips, no cheekbones, no chin anatomy, no
skin-like modelling. Only a very soft, barely visible ridge suggests the nose so the sunglasses can
rest on it. On this smooth surface there are ONLY three things: the thick straight black lacquer
eyebrows, the bold black lacquer horseshoe mustache (raised in relief, ends dropping past where the
mouth would be) and the Cartier-style sunglasses. Eyebrows + mustache + sunglasses ARE his face.
The head keeps its elegant oval shape, the ears and the hair.
```

### Kopf-Block B – El Facetado

```
The face is carved into sharp, flat geometric facets like a cut gemstone or a faceted sculpture: hard
straight edges, clean triangular and polygonal planes, each facet catching the light with a slightly
different brightness. No realistic skin modelling, no realistic eyes or lips. The eyebrows and the bold
horseshoe mustache are faceted black lacquer blocks set into the planes. The Cartier-style sunglasses sit
on a faceted nose ridge.
```

### Kopf-Block C – El Cubista

```
The face is built from shifted, overlapping flat porcelain planes in the spirit of early 20th-century
Spanish cubist sculpture: the nose is shown in profile while the face looks forward, the planes are
slightly offset with clean visible seams, the composition is a little asymmetric. No realistic eyes, no
realistic lips. The thick black lacquer eyebrows and the bold black lacquer horseshoe mustache are bold
graphic shapes placed on the planes. The Cartier-style sunglasses sit across the planes.
```

### Kopf-Block D – El Azulejo

```
The face is made of hundreds of tiny square warm-ivory porcelain tiles with fine, slightly darker grout
lines, like an unpatterned Spanish azulejo mosaic. The tiling simplifies the face into a smooth, almost
featureless form: no realistic eyes, no lips, no skin modelling. The thick black lacquer eyebrows and the
bold horseshoe mustache are made of glossy black tiles. The Cartier-style sunglasses rest on a softly
tiled nose ridge.
```

---

## Falls ChatGPT beim Editieren zu viel verändert

Den Prompt aus `KONZEPT_00_PORZELLAN.md` (Abschnitt 8, Variante A) nehmen und dort den Punkt „Face:“ durch den gewählten Kopf-Block ersetzen. In der AVOID-Zeile außerdem ergänzen: `realistic human face, realistic eyes, realistic lips, skin tone, make-up`.

**Korrektur-Sätze:**
- **Immer noch zu menschlich:** „Remove all remaining facial anatomy. Only the eyebrows, the mustache and the sunglasses remain on a smooth porcelain surface.“
- **Wirkt tot oder leer:** „Keep the abstract face, but tilt the head up slightly with more attitude, and warm up the porcelain.“
