# NEVS — site oficial

**A casa do artista na internet: música, história e contato num só endereço.**

> Projeto do [TEMPO+](https://tempomais.com.br) em parceria com o artista Nevs — Mais tempo para o que importa.

---

## O problema

O trabalho de um artista independente fica espalhado: as músicas estão num app, os clipes em outro e as fotos no Instagram. Quem quer contratar um show não sabe onde procurar.

## A solução

Uma página única que reúne tudo e leva o visitante a ouvir, seguir e entrar em contato:

- **Início** — destaque para o lançamento mais recente.
- **Biografia** — a trajetória do cantor, compositor e diretor musical de Nilópolis (RJ), com linha do tempo.
- **Discografia** — capas dos lançamentos com links diretos para ouvir.
- **Clipes e fotos** — galeria com o melhor do material visual.
- **Redes oficiais** — Spotify, YouTube e Instagram em um toque.
- **Contato** — e-mail direto para shows, parcerias, direção musical e imprensa.

## Cuidados no desenvolvimento

- Se adapta a celular, tablet e computador, porque a maior parte do público chega pelo celular.
- Imagens leves (WebP) e carregadas só quando aparecem na tela, para abrir rápido até com internet fraca.
- Respeita quem prefere menos animações nas configurações do aparelho.
- Uma página só, em HTML, CSS e JavaScript, sem etapa de compilação. Qualquer hospedagem simples serve, e a manutenção sai barata.

### Ver localmente

```sh
python -m http.server 5173
```

Depois, abra http://localhost:5173.

### Estrutura

- `index.html` — a página completa
- `assets/fotos` — fotos do artista
- `assets/capas` — capas dos lançamentos
- `assets/clipes` — miniaturas dos clipes

---

## Direitos

- **Código:** desenvolvido por Tarci Grota / TEMPO+. Está aberto aqui para consulta e portfólio.
- **Imagens, nomes e conteúdo artístico:** fotos, capas, miniaturas de clipes, textos e a marca NEVS pertencem ao artista e aos seus colaboradores. **Não podem ser copiados nem reutilizados** sem autorização do artista.

---

Feito por **Tarci Grota** · [TEMPO+](https://tempomais.com.br) · [@tempomais.studio](https://instagram.com/tempomais.studio)

Quer um site assim para o seu trabalho? Fale com a gente pelo site.
