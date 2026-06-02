# Guia CNH — Aprovação no DETRAN

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
[![Responsivo](https://img.shields.io/badge/Design-Responsivo-28a745?style=for-the-badge)](#)
[![Acessibilidade](https://img.shields.io/badge/Acessibilidade-WCAG-blue?style=for-the-badge)](#)

> **Resumo inteligente da apostila oficial + banco de questões para você arrasar na prova teórica do DETRAN.** 

---

## O que é este projeto? (Para iniciantes)

Este é um **guia de estudos digital e interativo** para quem está tirando a Primeira Habilitação (CNH) no Brasil. Em vez de carregar apostilas pesadas de 100 páginas, este projeto resume os 6 módulos obrigatórios do DETRAN em uma página web moderna, fácil de ler no celular ou no computador.

Além da teoria, ele possui um **Simulado Inteligente** que corrige suas respostas na hora, explica os erros e ajuda a fixar o conteúdo.

### Para quem é?
*   **Iniciantes:** Pessoas que nunca dirigiram e precisam aprender do zero.
*   **Usuários de Celular:** Quem prefere estudar no ônibus, no intervalo do trabalho ou em qualquer lugar.
*   **Pessoas com dificuldade em leitura:** O texto é dividido em tópicos, tabelas e usa emojis para facilitar a memorização visual.

---

## Funcionalidades Principais

1. **6 Módulos Completos:** Legislação, Sinalização, Direção Defensiva, Segurança, Meio Ambiente e Primeiros Socorros.
2. **Tabelas Resumidas:** Pontuação de infrações, limites de velocidade e categorias da CNH de forma visual.
3. **Simulado Interativo:** 3 modos de prova (Mini: 5 questões, Médio: 10 questões, Completo: 30 questões) com feedback imediato.
4. **Dicas de Ouro:** Destaque para as "pegadinhas" mais comuns da prova do DETRAN.
5. **Design Limpo:** Sem anúncios, sem distrações, focado 100% no aprendizado.

---

## Como Usar (Passo a Passo Simples)

Não precisa instalar nada! Siga estes 3 passos:

1. **Baixe o arquivo:** Salve o arquivo `guia_cnh_index.html` no seu computador ou celular.
2. **Abra o arquivo:** Dê um clique duplo nele. Ele abrirá automaticamente no seu navegador de internet (Chrome, Edge, Safari, Firefox).
3. **Estude:** Role a página para ler os resumos ou vá direto para a seção "Simulado DETRAN" no final da página para testar seus conhecimentos.

---

## Destaques Técnicos (Para Especialistas em TI)

Para desenvolvedores e arquitetos de software, este projeto demonstra a aplicação rigorosa de boas práticas de desenvolvimento web moderno, mesmo sendo um arquivo único (ou de estrutura leve).

### 1. Arquitetura e Performance
* **Single-Page Application (SPA) Leve:** Todo o conteúdo e a lógica do simulado estão contidos em um único documento (ou estrutura mínima), eliminando *requests* HTTP desnecessários e garantindo um **Tempo de Carregamento (FCP)** próximo de zero.
* **JavaScript Vanilla:** A lógica do simulado (pontuação, troca de questões, feedback) foi construída sem dependência de frameworks pesados (como React ou Vue), resultando em um *bundle size* minúsculo e execução instantânea em dispositivos de baixo desempenho (low-end).

### 2. HTML5 Semântico e SEO
* Uso correto de tags semânticas (`<header>`, `<section>`, `<article>`, `<table>`, `<nav>`) que melhoram a indexação por motores de busca e a interpretação por tecnologias assistivas.
* Estrutura de cabeçalhos (`h1` a `h3`) hierarquizada logicamente para facilitar a navegação por leitores de tela.

### 3. UX/UI e Design System
* **Hierarquia Visual:** Uso estratégico de cores (ex: vermelho para infrações, verde para dicas, amarelo para advertências) que segue os princípios da sinalização de trânsito real, criando uma associação cognitiva imediata.
* **Tabelas Responsivas:** As tabelas de pontuação e velocidades são formatadas para não "quebrar" o layout em telas de smartphones (Mobile-First).
* **Microinterações:** O simulado fornece feedback visual imediato (✅ / ❌) e barras de progresso, aplicando princípios de *Gamification* para manter o engajamento do usuário.

### 4. Acessibilidade (a11y)
* Contraste de cores adequado para leitura.
* Textos explicativos claros, evitando jargões jurídicos complexos sem a devida simplificação (Plain Language).

---

## Estrutura do Conteúdo

O guia é dividido nas seguintes seções lógicas:

| Módulo | Tópicos Chave |
| :--- | :--- |
| **1. Legislação** | Hierarquia da sinalização, Pontuação, Suspensão/Cassação, Categorias (A, B, C, D, E), Lei Seca. |
| **2. Sinalização** | Placas (Regulamentação, Advertência, Indicação), Sinalização horizontal e semáforos. |
| **3. Direção Defensiva** | 5 princípios, Distância de reação/frenagem, Visão de túnel, Regras de ultrapassagem e rotatórias. |
| **4. Segurança** | Cinto de segurança, Cadeirinhas (resolução do CONTRAN), Capacete, Airbag, Calçados proibidos. |
| **5. Meio Ambiente** | Poluentes (CO, CO₂), Cor da fumaça, Condução eficiente, Descarte de resíduos, Veículos elétricos/GNV. |
| **6. Primeiros Socorros** | Protocolo de cena segura, Sinalização (triângulo), Acionamento (192/193), O que **NÃO** fazer. |

---

## Próximos Passos (Roadmap de Evolução)

Se este projeto for escalado, as seguintes melhorias técnicas estão previstas:
- [ ] Transformar em **PWA (Progressive Web App)** para permitir instalação no celular e funcionamento *offline* total.
- [ ] Implementar **Dark Mode** automático baseado nas preferências do sistema operacional (`prefers-color-scheme`).
- [ ] Adicionar um banco de dados local (`localStorage`) para salvar o progresso do simulado do usuário entre as sessões.
- [ ] Integrar API de voz (Web Speech API) para ler as questões em voz alta (recurso de acessibilidade avançada).

---

## Licença e Créditos

Este material é um resumo educacional baseado na **Apostila Oficial do DETRAN** e no **Código de Trânsito Brasileiro (CTB)**. 
O código-fonte deste guia é de uso livre para fins educacionais e de estudo.

> **Aviso Legal:** Este guia é uma ferramenta de apoio aos estudos. Em caso de divergência, a legislação de trânsito vigente e o manual oficial do DETRAN do seu estado sempre prevalecem.

---
*Desenvolvido por Matheus Taylor com o foco na aprovação do condutor para a Prova Teórica do DETRAN.*
