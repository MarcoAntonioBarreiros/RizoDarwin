# 🧬 Darwin Simulations — Pond & Rizosfera

Simulações interativas de vida artificial e ecologia microbiana do solo, otimizadas para desktop e mobile.

## 🌊 Darwin's Pond
Simulação de vida artificial com:
- Física Verlet para organismos multicelulares
- 6 morfologias (sinuoso, radial, ramificado, planária, cefalópode, artrópode)
- 3 metabolismos (herbívoro, fotótrofo, predador)
- Genética com mutação e seleção natural
- Controles ambientais (temperatura, luminosidade)

## 🌱 Rizosfera v6e
Simulação da ecologia do solo com:
- Grade espacial 2D com difusão de nutrientes
- 13 guildas microbianas (Pseudomonas, Bacillus, Azospirillum, Rhizobium, etc.)
- Ciclos biogeoquímicos (N, P, Fe, C)
- Planta com Lei de Liebig e sistema de sinalização
- Diagnóstico em tempo real e recomendações de manejo
- Sistema de inoculação interativo

## 🚀 Como usar

### Online (GitHub Pages)
Acesse: `https://<seu-usuario>.github.io/darwin-simulations/`

### Local
```bash
git clone https://github.com/<seu-usuario>/darwin-simulations.git
cd darwin-simulations
# Abra index.html no navegador, ou use um servidor local:
python3 -m http.server 8000
```

## 📱 Responsividade
- **Desktop**: Sidebar fixa à esquerda com controles completos
- **Mobile/Tablet**: Sidebar retrátil (botão ☰), suporte a pinch-zoom e pan por toque
- Alternância entre simulações via botões na barra superior

## 🎮 Controles
| Ação | Desktop | Mobile |
|------|---------|--------|
| Zoom | Scroll do mouse | Pinch (2 dedos) |
| Pan | Arrastar | Arrastar (1 dedo) |
| Reset zoom | Duplo-clique | Duplo-toque |
| Sidebar | Sempre visível | Botão ☰ |
| Trocar simulação | Botões ou teclas 1/2 | Botões na barra |

## 📂 Estrutura
```
darwin-simulations/
├── index.html          # Página principal com navegação
├── darwinpond.html     # Simulação Darwin's Pond
├── darwinrizo.html     # Simulação Rizosfera v6e
└── README.md
```

## 🔧 Deploy no GitHub Pages

1. Crie um repositório no GitHub
2. Faça upload dos arquivos (ou `git push`)
3. Vá em **Settings → Pages**
4. Em *Source*, selecione **Deploy from a branch**
5. Escolha **main** e **/ (root)**
6. Clique **Save**
7. Aguarde ~1 min, o site estará em `https://<usuario>.github.io/<repo>/`

## 👨‍🔬 Autor
**Prof. Dr. Marco A. Dallabrida** — UFPR Palotina  
Grupo de Pesquisa FIXTEC — Fixação Biológica de Nitrogênio e Microbiologia do Solo

## 📄 Licença
Uso educacional e acadêmico.
