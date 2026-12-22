# Prompts prontos — "Chuva no 402" (Fooocus + Wan)

Para usar nos notebooks deste repositório. No Fooocus, cole um prompt por vez,
mantenha a mesma **seed** em todos os quadros para a personagem continuar parecendo
a mesma pessoa, e gere 1 imagem por vez na T4 gratuita.

## Configuração no Fooocus

- Aspect ratio: `896×1152` (vertical, quadro de manhwa)
- Performance: `Quality`
- Styles: `Fooocus V2`, `SAI Anime` (ou `MRE Dynamic Illustration`)
- Seed fixa: `402402` (anote se trocar)
- Negative prompt (cole em Advanced > Negative Prompt):

```text
blurry, deformed hands, extra fingers, bad anatomy, watermark, text, logo, low quality, duplicate person
```

## Ficha da personagem (repita no começo de todo prompt)

```text
adult woman 27 years old, long wavy brown hair, brown eyes, curvy body,
manhwa style, clean digital art, warm cinematic lighting, POV shot from a man's perspective,
only the man's hands visible at the edge of the frame
```

## Quadros — Capítulo 4 (mais apimentado, implícito com faixa branca)

### Quadro 1 — A porta, de novo
```text
adult woman 27 years old, long wavy brown hair wet from rain, tight summer dress soaked by rain,
standing in an apartment hallway in front of a locked door, biting her lower lip, playful guilty expression,
looking directly at camera, POV shot, man's hand opening the door, night, rain on window, manhwa style
```

### Quadro 2 — O corredor
```text
adult woman 27 years old, long wavy brown hair, wet summer dress, leaning against hallway wall,
pulling a man closer by his shirt collar, POV shot, only the man's hands visible on her waist over the dress,
intense romantic tension, looking up at camera, warm hallway light, manhwa style
```

### Quadro 3 — O sofá
```text
adult woman 27 years old, long wavy brown hair, sitting close on a sofa facing camera,
leaning in slowly, hand on the man's chest, POV shot, only the man's hands visible,
strong romantic tension, evening warm light, manhwa style, clean digital art
```

### Quadro 4 — O sussurro
```text
close-up POV, adult woman 27 years old, long wavy brown hair, dress strap slipping off one shoulder,
whispering close to camera, half-closed eyes, blushing, warm low light, manhwa style
```

### Quadro 5 — A faixa branca (implícito)
```text
implied intimate scene covered by a large diagonal white censor stripe across the center of the frame,
only intertwined hands gripping bedsheets and hair spread on a pillow visible at the edges,
warm bedroom lamp light, manhwa style, no explicit content shown
```

### Quadro 6 — Manhã seguinte
```text
adult woman 27 years old, long wavy brown hair messy, wearing an oversized men's t-shirt,
holding a coffee mug in a sunny kitchen, satisfied playful smile looking at camera, POV shot, manhwa style
```

## Trailer no Wan 2.1 (notebook 02)

Workflow `wan21_1.3b_t2v_480p`, 832×480, 33 frames. Prompt positivo:

```text
manhwa style animation, rainy apartment hallway at night, adult woman with long wet brown hair
in a summer dress laughing shyly in front of a locked door, neighbor opening the door with a towel,
camera slowly pushing in, warm light from the doorway, romantic tension, smooth motion
```

Prompt negativo:

```text
blurry, distorted, deformed, watermark, text, static, frozen, low quality
```

## Dicas de teste

1. Teste primeiro o **Quadro 1**. Se a personagem sair do seu gosto, ajuste a ficha
   (cabelo, corpo, roupa) antes de gerar os outros.
2. Para a mesma personagem em todos os quadros: mesma seed + mesma ficha +,
   se quiser, use o Quadro 1 como **Image Prompt** (aba Input Image) com peso baixo.
3. Os balões de fala entram depois, na montagem da página — não peça texto no prompt,
   o modelo erra as letras.
