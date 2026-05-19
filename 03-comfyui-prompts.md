# ComfyUI image prompts

## Important: do NOT generate Ashley's face
Use a real photo of Ashley as the hero image. AI-generated faces in trust-based service ads (notary, lawyer, doctor) consistently underperform — uncanny-valley kills conversion and there's a real ethics/disclosure problem if it looks like a different real person.

Use ComfyUI for **scene and supporting imagery** only:
- Documents being signed (hands only, no face)
- Local Bay County / Florida backdrops
- Notary seal/stamp close-ups
- Warm domestic scenes (kitchen table, porch, hospital room)

---

## Image A — "Hands signing at a kitchen table" (recommended primary)

**Model:** SDXL 1.0 or Flux.1 dev
**Aspect ratio:** 1:1 (1080×1080) for feed, also export 4:5 (1080×1350) for IG feed

### Positive prompt
```
A warm, naturally lit photograph of two pairs of hands at a wooden kitchen table,
one hand placing a notary embosser stamp on a legal document,
the other signing with a fountain pen, manila folder and reading glasses to the side,
a coffee mug and a small bouquet of white flowers in the soft-focus background,
morning sunlight through a window with sheer curtains,
shallow depth of field, 50mm lens, photorealistic, candid, warm color grade,
slight golden hour tones, professional photography, no faces visible
```

### Negative prompt
```
faces, people, blurry hands, deformed fingers, extra fingers, missing fingers,
text, watermark, signature, logo, oversaturated, stock photo look, plastic skin,
cold lighting, fluorescent light, office cubicle, modern glass building
```

### Recommended ComfyUI settings
- Steps: 30–40 (SDXL) / 20–25 (Flux)
- CFG: 6.5–7.5 (SDXL) / 3.5 (Flux)
- Sampler: DPM++ 2M Karras (SDXL) / Euler (Flux)
- Generate 8 variants, pick the cleanest hands

---

## Image B — "Notary at the front door" (alternative)

### Positive prompt
```
A photograph of a friendly female professional from behind, mid-30s, dressed in a
crisp light-blue blouse and dark slacks, holding a leather portfolio and a small
notary kit, standing on the front porch of a coastal Florida home with white siding
and a screen door, hibiscus flowers in a planter, afternoon sun, palm tree in
soft-focus background, photorealistic, warm and inviting, professional photography,
shot from behind so the face is not visible
```

### Negative prompt
```
face visible, front-facing portrait, deformed body, multiple people, text, watermark,
logo, beach scene, swimsuit, urban skyline, snow, neon, fantasy elements,
oversaturated, stock photo look
```

---

## Image C — "Notary seal close-up + signed document" (supporting imagery / carousel slide 2)

### Positive prompt
```
A close-up macro photograph of a brass notary embosser pressing into a legal document,
raised seal visible, fountain pen and signed signature line beside it, soft natural
window light, wooden desk surface, very shallow depth of field, photorealistic,
professional photography, warm tones, editorial quality
```

### Negative prompt
```
hands, faces, text on document readable, watermark, oversaturated, plastic look,
fluorescent light, modern office, gavel, courtroom
```

---

## Image D — "Hospital bedside paperwork" (for POA / advance directive angle, if you want to test it)

Use with sensitivity. Test this only after the kitchen-table creative is running cleanly.

### Positive prompt
```
A photograph of a clipboard with legal documents resting on a hospital tray table,
a gentle hand of an adult daughter (visible from the wrist down) holding the older
hand of an elderly parent in a hospital bed, soft warm overhead light, blurred
hospital room background, calm and dignified mood, photorealistic, shallow depth of
field, no faces visible, no medical equipment in foreground, editorial photography
```

### Negative prompt
```
faces, distressed expressions, blood, medical equipment in foreground, surgery,
fluorescent harsh lighting, sad mood, dark tones, deformed hands
```

---

## Post-generation checklist before using any image
1. **Hands look real?** Count fingers. AI models still mangle hands ~20% of the time.
2. **No accidental text?** Especially on documents — gibberish text reads as "fake" instantly.
3. **No accidental logos / brand marks?** Pens, papers, mugs.
4. **No fake signatures?** Document signature lines should be empty or a non-identifying squiggle.
5. **Color graded warm?** Cold/blue tones read as "corporate," not "I trust her."
6. **Export as PNG**, then convert to JPEG ~85% quality for upload (smaller file, no quality loss visible).

---

## A note on adding text overlays
Don't bake headlines into the image in ComfyUI. Add text in a second pass (Photoshop, Canva, GIMP, even Figma) so you can:
- A/B test headlines without regenerating images
- Comply with Meta's old 20% text rule (relaxed but still favored by the algorithm)
- Keep the image clean for organic posting too

Recommended overlay style:
- Bottom-left or bottom-right corner only
- Semi-transparent dark band behind text
- Sans-serif font (Inter, Montserrat, Poppins)
- White text, ~60px on a 1080×1080 image
