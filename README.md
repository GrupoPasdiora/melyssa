# Diagnóstico ELO — Mel Figueiredo

> O espelho estratégico que revela o que está desalinhando seu negócio.

---

## Estrutura do Projeto

```
site-elo/
├── index.html                          ← Landing page (entrada do funil)
├── resultado/
│   ├── essencia.html                   ← Página de resultado: Pilar Essência
│   ├── lideranca.html                  ← Página de resultado: Pilar Liderança
│   └── organizacao.html                ← Página de resultado: Pilar Organização
├── pdf/
│   ├── diagnostico-elo-essencia.pdf    ← PDF do Pilar Essência
│   ├── diagnostico-elo-lideranca.pdf   ← PDF do Pilar Liderança
│   └── diagnostico-elo-organizacao.pdf ← PDF do Pilar Organização
└── diagnostico-completo.html           ← Versão editorial completa (opcional)
```

## Fluxo do Funil

```
[Landing Page] → [Google Forms] → [Cálculo do pilar fraco] → [Página de Resultado]
   index.html      (já existe)       (manual ou automação)     resultado/X.html
                                                                    ↓
                                                              Vídeo + PDF + CTA
```

## Como Funciona

1. A pessoa acessa a **landing page** (`index.html`)
2. Clica em "Fazer o Diagnóstico" → abre o **Google Forms**
3. Responde as 15 perguntas (5 por pilar)
4. A Mel (ou automação) calcula qual pilar teve menor pontuação
5. Envia o link da **página de resultado** correspondente:
   - `resultado/essencia.html`
   - `resultado/lideranca.html`
   - `resultado/organizacao.html`
6. Na página de resultado, a pessoa assiste ao **vídeo da Mel** e **baixa o PDF**
7. O CTA final direciona pra **mentoria via WhatsApp**

## Deploy (GitHub Pages)

1. Crie um repositório (ex: `diagnostico-elo`)
2. Faça upload de toda a pasta `site-elo/` na branch `main`
3. Ative Pages em **Settings → Pages → Source: main / root**
4. URLs finais:
   - `https://seuusuario.github.io/diagnostico-elo/`
   - `https://seuusuario.github.io/diagnostico-elo/resultado/essencia.html`
   - `https://seuusuario.github.io/diagnostico-elo/resultado/lideranca.html`
   - `https://seuusuario.github.io/diagnostico-elo/resultado/organizacao.html`

## O que substituir antes de publicar

### 1. Vídeos (nas 3 páginas de resultado)
Cada página tem um placeholder para o vídeo. Descomente o `<iframe>` e coloque a URL:

```html
<!-- YouTube -->
<iframe src="https://www.youtube.com/embed/SEU_VIDEO_ID" allowfullscreen></iframe>

<!-- Vimeo -->
<iframe src="https://player.vimeo.com/video/SEU_VIDEO_ID" allowfullscreen></iframe>
```

### 2. WhatsApp (em todas as páginas com CTA)
Trocar `SEUNUMERO` pelo número real com código do país:

```html
<a href="https://wa.me/5569XXXXXXXXX?text=QUERO%20MENTORIA">
```

### 3. Caminho dos PDFs (nas páginas de resultado)
Se a estrutura de pastas mudar, ajustar o `href` do botão de download:

```html
<a href="../pdf/diagnostico-elo-essencia.pdf" download>
```

## Paleta

| Cor | Hex | Uso |
|-----|-----|-----|
| Marsala | `#7B2D3B` | Pilar Essência, cor principal |
| Gold | `#C9A96E` | Pilar Liderança, acentos |
| Green | `#6B8F71` | Pilar Organização |
| Charcoal | `#2C2426` | Fundos escuros |
| Cream | `#FBF7F0` | Fundo claro |

---

**Desenvolvido por [GrupoPasdiora](https://github.com/grupopasdiora)**
