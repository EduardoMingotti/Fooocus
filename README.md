# Colab IA Grátis — imagens e vídeos na GPU T4 gratuita

Notebooks meus, para não depender de link de terceiro que sai do ar. Cada um abre no Google Colab,
confere a GPU, instala tudo num ambiente isolado (Python antigo compatível, sem quebrar no Python 3.13
do Colab atual) e abre a interface web. É só clicar, ligar a **T4 GPU** e **Executar tudo**.

| Notebook | Para quê | Abrir no Colab |
|---|---|---|
| `01_fooocus_imagens.ipynb` | Imagens com Fooocus (SDXL) | [Abrir](https://colab.research.google.com/github/EduardoMingotti/Fooocus/blob/main/01_fooocus_imagens.ipynb) |
| `02_wan21_comfyui_video.ipynb` | **Vídeo (recomendado):** Wan 2.1 1.3B no ComfyUI, 480p | [Abrir](https://colab.research.google.com/github/EduardoMingotti/Fooocus/blob/main/02_wan21_comfyui_video.ipynb) |
| `03_framepack_video_experimental.ipynb` | Vídeo imagem→vídeo com FramePack (experimental no gratuito: baixa +30 GB e usa muita RAM) | [Abrir](https://colab.research.google.com/github/EduardoMingotti/Fooocus/blob/main/03_framepack_video_experimental.ipynb) |

## Regras para não derrubar a sessão gratuita (T4, 15 GB VRAM, ~12,7 GB RAM)

- Um notebook por vez. Não rode Fooocus e ComfyUI na mesma sessão.
- Fooocus: resolução padrão até ~1152×896, 1–2 imagens por vez, sem refiner+upscale+image prompt juntos no primeiro teste.
- Wan: fique no **1.3B, 832×480, 33–49 frames, batch 1**. Nada de 14B ou 720p no gratuito.
- FramePack: comece com 5 segundos. Se a sessão cair, é a RAM — volte para o Wan.
- A sessão do Colab é temporária: fechou/caiu, some tudo. Para guardar os resultados, ligue
  `USAR_DRIVE = True` na célula opcional de cada notebook **antes** de executar tudo.
- Os links da interface (`gradio.live` / `trycloudflare.com`) são públicos para quem tiver o link.
  Não compartilhe enquanto a sessão estiver aberta.

## O que cada notebook faz por baixo

- Baixa o código oficial (Fooocus / ComfyUI / FramePack) travado num commit conhecido, para uma
  atualização futura não quebrar o notebook de um dia para o outro.
- Cria ambiente isolado com `uv`: Python 3.11 (Fooocus/FramePack) ou 3.12 (ComfyUI), porque as
  bibliotecas dessas ferramentas não instalam no Python 3.13 do Colab atual.
- Trava as dependências que costumam conflitar (`gradio`, `fastapi`, `pydantic`, `numpy`, `httpx`)
  nas versões da época de cada ferramenta.
- Modelos vêm das fontes oficiais (Hugging Face). Eles são baixados de novo a cada sessão nova —
  é o preço do Colab gratuito.

Workflow pronto do Wan: [`workflows/wan21_1.3b_t2v_480p.json`](workflows/wan21_1.3b_t2v_480p.json)
(o notebook 02 já deixa ele salvo dentro do ComfyUI).
