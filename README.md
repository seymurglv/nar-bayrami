# Nar Bayramı

A small, juicy web toy set at the pomegranate fair in Goychay (Göyçay), Azerbaijan.

Stroll past five growers' stalls. At each one, squeeze a pomegranate until it creaks, drag to tear it open, tap the arils to eat them, and see how sweet or sour it is. After all five, pick a winner and share the line.

Built with AI. One HTML file, plain JavaScript on a 2D canvas, sound synthesised with WebAudio, no libraries.

## Play
- **Touch:** swipe to stroll, tap a pomegranate, then follow the hint at the bottom.
- **Mouse:** drag or scroll to stroll, click a pomegranate.
- **Keyboard:** ← → to stroll, Enter or Space to pick up, hold Space to squeeze, Space to crack and to eat, Esc to put it down, M to mute, R to start over.

## The fruit
The five varieties and their traits come from Goychay sources: AZERTAC, UNESCO's listing of Nar Bayramı, and variety studies of the Goychay collection (Hafizov & Hafizov 2026; Huseynova 2025).

| Variety | What's true about it |
|---|---|
| Gülöyşə | Thin skin, very juicy, sweet-sour; Goychay's best seller and the jam pomegranate |
| Şah nar | Sour, nearly 3% acid |
| Bala Mürsəl | Thick skin, low acidity, ripens early |
| Qırmızı qabıq | "Red peel": thin rind, about 61% juice |
| Şirin nar | Sweet and large |

The growers and their lines are made up.

## Run locally
Any static server works, for example:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Fonts
Calistoga and Nunito, self-hosted from Google Fonts (SIL Open Font License).

## License
MIT
