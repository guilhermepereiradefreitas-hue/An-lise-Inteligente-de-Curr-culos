# Lens — Análise Inteligente de Currículos

> Ferramenta web de análise de currículos com IA, comparação de candidatos, histórico persistente e exportação de relatórios. Desenvolvida para equipes de RH e recrutadores.

---

## Sumário

- [Visão Geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Stack Tecnológica](#stack-tecnológica)
- [Como Usar](#como-usar)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Histórico de Versões](#histórico-de-versões)
- [Autor](#autor)

---

## Visão Geral

O **Lens** é uma aplicação web single-file (HTML + CSS + JS) que permite a recrutadores e equipes de RH analisar currículos em PDF em relação a descrições de vagas, utilizando a API da Anthropic (Claude) para gerar análises detalhadas com pontuações, identificação de gaps e **pontos cegos** — informações que o CV não evidencia mas que são relevantes para a decisão de contratar.

A aplicação não requer backend, instalação ou servidor. Basta abrir o arquivo `.html` em um navegador moderno.

---

## Funcionalidades

### v2.1.0 — Atual

| Funcionalidade | Descrição |
|---|---|
| **Upload de PDF** | Arraste ou selecione currículos em PDF via interface intuitiva |
| **Análise por IA** | Integração com Claude Sonnet via API da Anthropic |
| **Score geral (0–100)** | Pontuação visual com anel animado e código de cores |
| **Subscores** | Avaliação separada de Experiência, Técnico, Soft Skills e Apresentação |
| **Veredicto** | Recomendação clara: Avançar / Avaliar / Não Recomendado |
| **Pontos Fortes** | Lista de diferenciais do candidato para a vaga |
| **Gaps identificados** | Lacunas específicas em relação à descrição da vaga |
| **Pontos Cegos** | O que o CV não mostra — padrões ocultos, riscos e sinais não evidentes |
| **Perguntas de entrevista** | 5 perguntas geradas para investigar gaps e pontos cegos |
| **Comparação de candidatos** | Análise lado a lado de múltiplos candidatos, ordenados por score |
| **Histórico persistente** | Análises salvas automaticamente com `window.storage` entre sessões |
| **Exportação** | Relatório completo exportado em HTML (imprimível como PDF via navegador) |
| **Design responsivo** | Interface adaptada para desktop e mobile |

---

## Stack Tecnológica

| Camada | Tecnologia |
|---|---|
| Interface | HTML5 + CSS3 + JavaScript (Vanilla) |
| Tipografia | Fraunces (display) · Syne (corpo) · IBM Plex Mono (código) |
| Leitura de PDF | [PDF.js](https://mozilla.github.io/pdf.js/) v3.11.174 (Mozilla) |
| IA / LLM | Anthropic Claude Sonnet (`claude-sonnet-4-20250514`) |
| Armazenamento | `window.storage` (persistência entre sessões no Claude.ai) |
| Deploy | Single-file HTML — sem dependências de servidor ou build |

---

## Como Usar

### Pré-requisitos

- Navegador moderno (Chrome, Firefox, Edge, Safari)
- Acesso à API da Anthropic (a chave é gerenciada automaticamente no ambiente Claude.ai)

### Passo a Passo

```
1. Abra o arquivo lens-pro.html no navegador

2. Aba "Analisar":
   - Preencha o nome do candidato e o cargo disputado
   - Faça upload do currículo em PDF (arraste ou clique)
   - Cole a descrição completa da vaga
   - Clique em "Analisar Candidato →"

3. Leia o resultado:
   - Score geral e veredicto no topo
   - Subscores por dimensão
   - Pontos fortes e gaps
   - Pontos cegos (⚑) — seção mais crítica
   - Perguntas sugeridas para entrevista

4. Aba "Comparar":
   - Após analisar, clique em "+ Adicionar à comparação"
   - Repita para outros candidatos
   - Acesse a aba Comparar para visualizar lado a lado

5. Exportar:
   - Clique em "⬇ Exportar PDF" nos resultados
   - O navegador baixa um .html formatado
   - Use Ctrl+P → "Salvar como PDF" para gerar o PDF final

6. Histórico:
   - Todas as análises são salvas automaticamente
   - Acesse na aba "Histórico" a qualquer momento
   - Clique em qualquer item para rever a análise completa
```

---

## Estrutura do Projeto

```
lens-pro/
├── lens-pro.html        # Aplicação completa (single-file)
├── README.md            # Este arquivo
└── exports/             # Relatórios exportados (gerados pelo usuário)
    └── Lens_[Nome]_[Cargo].html
```

> **Nota:** Por ser single-file, todo o CSS, JavaScript e estrutura HTML estão contidos em `lens-pro.html`. Não há dependências locais — as bibliotecas são carregadas via CDN.

---

## Histórico de Versões

### v2.1.0 — 19/02/2026
**Funcionalidades adicionadas:**
- Comparação de múltiplos candidatos com ranking automático por score
- Histórico de análises persistente entre sessões via `window.storage`
- Exportação de relatório completo em HTML/PDF
- Campos de nome do candidato e cargo disputado
- Rodapé com versão, autor e copyright
- Refatoração completa do layout para tema dark com design system unificado
- Navegação por abas (Analisar / Comparar / Histórico)
- Loading overlay com barra de progresso animada

**Correções:**
- Melhoria na extração de texto de PDFs com múltiplas páginas
- Tratamento de erros aprimorado na chamada à API

---

### v1.0.0 — 18/02/2026
**Lançamento inicial:**
- Upload de PDF e extração de texto via PDF.js
- Análise por IA com score geral (0–100)
- 4 subscores: Experiência, Habilidades Técnicas, Cultura/Soft Skills, Apresentação
- Pontos fortes e gaps em relação à vaga
- Pontos cegos — diferencial principal da ferramenta
- 5 perguntas de entrevista geradas automaticamente
- Veredicto: Avançar / Avaliar com Atenção / Não Recomendado
- Tema claro (paper) com tipografia editorial (Playfair Display + DM Sans)
- Interface responsiva para desktop e mobile

---

## Licença

© 2026 Lens. Todos os direitos reservados.

Este projeto foi desenvolvido de forma proprietária. Nenhuma parte deste código pode ser reproduzida, distribuída ou utilizada sem autorização expressa do autor.

---

## Autor

**Guilherme Pereira**  
v2.1.0 · Lens — Análise Inteligente de Currículos  
© 2026 Lens. Todos os direitos reservados.
