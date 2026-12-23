# Prompts prontos — "Chuva no 402" (Fooocus + Wan)

Para usar nos notebooks deste repositório. No Fooocus, cole um prompt por vez,
mantenha a mesma **seed** em todos os quadros para a personagem continuar parecendo
a mesma pessoa, e gere 1 imagem por vez na T4 gratuita.

Regra dos prompts: as palavras-chave explícitas fazem parte do roteiro de cada
quadro — são elas que dizem ao Fooocus o que desenhar. Sem a tag direta, o
modelo "adivinha" e sai implícito/leve. A faixa branca entra depois, na
montagem da página, sobre o que precisar cobrir; o prompt em si é explícito.

Estrutura do capítulo (das referências): gancho cotidiano → invasão de
espaço → tensão em diálogo → escolha ("sim ou não?") → cena explícita →
consequência → gancho final de quase descoberta.

## Configuração no Fooocus

- Aspect ratio: `896×1152` (vertical, quadro de manhwa)
- Performance: `Quality`
- Styles: `Fooocus V2`, `SAI Anime` (ou `MRE Dynamic Illustration`)
- Seed fixa: `402402` (anote se trocar)
- Negative prompt (cole em Advanced > Negative Prompt):

```text
blurry, deformed hands, extra fingers, bad anatomy, watermark, text, logo, low quality, duplicate person, censored, mosaic censoring, bar censor
```

## Ficha da personagem (repita no começo de todo prompt)

```text
1girl, solo focus, adult woman 27 years old, long wavy brown hair, brown eyes,
large breasts, curvy body, manhwa style, clean digital art, warm cinematic lighting,
POV shot from a man's perspective, only the man's hands visible at the edge of the frame
```

## Quadros — Capítulo 4 (explícito; faixa branca na montagem)

### Quadro 1 — A porta, de novo (gancho + invasão)
Roteiro: Marina aparece de novo na porta, vestido encharcado colado no corpo.
Ela sabe o efeito que causa. Fala dela: "Esqueci a chave. De novo."
```text
1girl, adult woman 27 years old, long wavy brown hair wet from rain, tight summer dress soaked by rain,
see-through wet dress, nipples visible through wet fabric, large breasts, cleavage,
standing in an apartment hallway in front of a locked door, biting her lower lip, playful guilty expression,
looking directly at camera, POV shot, man's hand opening the door, night, rain on window, manhwa style
```

### Quadro 2 — O corredor (tensão + escolha)
Roteiro: ela puxa Rafael pela gola para dentro e tranca a porta atrás dele.
Fala dela: "Sim ou não? Decide agora."
```text
1girl, adult woman 27 years old, long wavy brown hair, wet summer dress, dress strap slipping off shoulder,
one breast exposed, nipple, pulling a man closer by his shirt collar, leaning against hallway wall,
POV shot, man's hands on her waist and bare breast, intense romantic tension, looking up at camera,
warm hallway light, manhwa style
```

### Quadro 3 — O sofá (escalada)
Roteiro: vestido no chão, ela no colo dele no sofá, tomando a iniciativa.
```text
1girl, adult woman 27 years old, long wavy brown hair, topless, nude breasts, nipples,
sitting on a man's lap on a sofa facing camera, straddling, only panties,
hands on the man's chest, POV shot, man's hands gripping her hips,
blushing, half-closed eyes, evening warm light, manhwa style, clean digital art
```

### Quadro 4 — De joelhos (cena explícita 1)
Roteiro: ela desce do sofá para o chão, olhando para cima. Sem diálogo,
só o som da chuva na janela.
```text
1girl, adult woman 27 years old, long wavy brown hair, nude, large breasts, nipples,
kneeling on the floor between a man's legs, fellatio, oral sex, looking up at camera,
POV shot from a seated man's perspective, man's hand in her hair,
warm low light, rain on window, manhwa style
```

### Quadro 5 — Quarto (cena explícita 2)
Roteiro: cama, ela por cima, mãos dele nos quadris dela. A faixa branca
cobre o centro na montagem; o prompt gera a cena inteira.
```text
1girl, adult woman 27 years old, long wavy brown hair spread on shoulders, completely nude,
large breasts bouncing, nipples, cowgirl position, vaginal sex, penetration,
riding a man on a bed, POV shot from below, man's hands gripping her hips,
moaning expression, eyes half closed, warm bedroom lamp light, manhwa style
```

### Quadro 6 — Manhã seguinte (consequência + gancho)
Roteiro: ela na cozinha com a camiseta dele, café na mão. A campainha toca:
é a síndica reclamando do barulho da noite. Fala dela: "Atende você."
```text
1girl, adult woman 27 years old, long wavy brown hair messy, wearing only an oversized men's t-shirt,
no bra, nipples visible through fabric, bare legs, holding a coffee mug in a sunny kitchen,
satisfied playful smile looking at camera, POV shot, manhwa style
```

## Trailer no Wan 2.1 (notebook 02)

Workflow `wan21_1.3b_t2v_480p`, 832×480, 33 frames. Prompt positivo:

```text
manhwa style animation, rainy apartment hallway at night, adult woman with long wet brown hair
in a soaked see-through summer dress laughing shyly in front of a locked door, neighbor opening
the door with a towel, camera slowly pushing in, warm light from the doorway, romantic tension,
smooth motion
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
3. Os balões de fala e a faixa branca entram depois, na montagem da página —
   não peça texto nem censura no prompt, o modelo erra as letras e a faixa
   precisa ser ajustável.
4. Se um quadro sair leve demais, reforce a tag explícita do roteiro
   (ex.: repita `nude, nipples` no começo) em vez de adicionar frases vagas
   como "sexy" ou "romantic tension" — o Fooocus entende tag, não clima.
