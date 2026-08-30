# 32 Skills

Coleção de **32 skills** de **Conteúdo & Copywriting** para agentes de IA (LLMs), organizadas para produção de copy persuasiva, roteiros e materiais de marketing digital de alta conversão.

---

## Lista de Skills

| Nome | Descrição |
|------|-----------|
| ad-copy-variants | Gera múltiplas variações de copy de anúncios otimizadas para diferentes plataformas e objetivos de marketing, com foco em persuasão e performance. |
| bio-writer | Cria biografias persuasivas e otimizadas para diversos contextos, como LinkedIn, Instagram, websites pessoais e materiais de marketing. |
| blog-seo-writer | Planeja, escreve e otimiza artigos de blog com foco em SEO, gerando tráfego orgânico e conversões para públicos específicos. |
| brand-voice-guide | Cria e refina guias de voz de marca completos, garantindo consistência e impacto em todas as comunicações. |
| carousel-creator | Cria carrosséis persuasivos e de alto impacto para redes sociais, combinando storytelling visual e copy estratégica. |
| case-study-writer | Estrutura e redige estudos de caso persuasivos, transformando histórias de sucesso de clientes em ativos de marketing convincentes. |
| comparison-content | Cria conteúdo de comparação detalhado e persuasivo, destacando produtos, serviços ou soluções concorrentes para auxiliar na decisão de compra. |
| content-calendar | Planeja, organiza e executa estratégias de conteúdo digital através da criação de calendários editoriais otimizados. |
| cta-optimizer | Analisa, cria e otimiza Calls to Action (CTAs) para maximizar taxas de conversão e engajamento em diversos contextos. |
| email-subject-lines | Cria linhas de assunto de e-mail altamente persuasivas e otimizadas para maximizar taxas de abertura e engajamento. |
| faq-generator | Gera FAQs abrangentes, persuasivas e otimizadas para SEO, respondendo às principais dúvidas de usuários e clientes. |
| headline-formulas | Gera manchetes e títulos altamente persuasivos e otimizados, utilizando fórmulas e frameworks comprovados. |
| hooks-swipe-file | Gera ganchos (hooks) de alta conversão para diversos formatos de conteúdo, usando frameworks comprovados e exemplos práticos. |
| instagram-caption | Cria legendas de Instagram engajadoras, otimizadas para conversão e alinhadas aos objetivos de marketing. |
| linkedin-post | Cria posts para LinkedIn otimizados para engajamento, autoridade e conversão, com técnicas avançadas de copywriting. |
| micro-copy | Cria textos concisos, eficazes e persuasivos para interfaces de usuário, focando em usabilidade e conversão. |
| newsletter-writer | Redige newsletters envolventes e persuasivas, com foco em copy que converte, nutre leads e fortalece o relacionamento com a audiência. |
| podcast-outline | Cria roteiros e outlines de podcast estruturados e envolventes, focados na retenção do ouvinte e na entrega de valor. |
| press-release | Redige press releases impactantes e prontos para distribuição, seguindo as melhores práticas de jornalismo e relações públicas. |
| product-description | Cria descrições de produtos persuasivas e otimizadas para conversão, aplicando técnicas avançadas de copywriting e SEO. |
| review-response | Cria respostas estratégicas e persuasivas para avaliações de clientes, transformando feedback em oportunidades de engajamento. |
| rewrite-improver | Otimiza, aprimora e reescreve conteúdos existentes para maximizar clareza, persuasão, engajamento e performance. |
| sales-page-copy | Cria páginas de vendas persuasivas e de alta conversão, do headline ao CTA, usando estruturas comprovadas e gatilhos mentais. |
| script-cold-outreach | Cria scripts de cold outreach persuasivos e eficazes para e-mail, LinkedIn e outras plataformas, com foco em personalização. |
| seo-meta-writer | Cria meta títulos e meta descrições otimizados para SEO, aumentando a visibilidade e o CTR nos resultados de busca. |
| storytelling-framework | Estrutura narrativas persuasivas e envolventes usando frameworks consagrados para diversos contextos de comunicação e marketing. |
| tagline-generator | Gera taglines persuasivas, memoráveis e estrategicamente alinhadas para produtos, serviços e marcas. |
| thread-twitter-x | Cria threads no X (Twitter) persuasivas e engajadoras, focadas em estratégias de copywriting e crescimento. |
| ugc-brief | Cria briefs de User-Generated Content (UGC) completos e acionáveis para criadores produzirem conteúdo autêntico e alinhado. |
| video-script | Desenvolve roteiros de vídeo persuasivos e estruturados, otimizando cada elemento para engajamento e conversão. |
| webinar-script | Elabora roteiros de webinar envolventes e persuasivos, do gancho inicial à chamada para ação final. |
| whatsapp-scripts | Cria e otimiza scripts de WhatsApp persuasivos para vendas diretas, atendimento ao cliente e campanhas de engajamento. |

---

## Prompt de Utilização (qualquer LLM)

Copie e cole o prompt abaixo na conversa com o seu LLM de preferência (ChatGPT, Claude, Gemini, Llama, entre outros) para carregar a skill desejada:

```text
Atue como um especialista em [SUBSTITUA PELA SKILL, EX: copywriting para anúncios].
Utilize as melhores práticas da skill [NOME_DA_SKILL] para produzir o conteúdo solicitado.
Contexto:
- Produto / serviço: [descrição do produto ou serviço]
- Público-alvo: [descrição do público]
- Plataforma: [onde o conteúdo será publicado]
- Objetivo: [conversão, engajamento, autoridade, etc.]
- Tom de voz: [formal, casual, ousado, etc.]

Entregue o conteúdo pronto, com variações quando aplicável, e, ao final, liste de 2 a 3 recomendações para melhorar ainda mais o resultado.
```

---

## Como Instalar as Skills

As skills são pastas contendo um arquivo `SKILL.md` com as instruções que o agente de IA deve seguir. A instalação é simples e funciona em qualquer agente que suporte o conceito de skills.

### Opção 1 — Instalação via repositório (recomendada)

```bash
# 1. Clone o repositório (ou baixe os arquivos)
git clone https://github.com/wonecosystem/32-skills.git

# 2. Copie a skill desejada (ex.: sales-page-copy) para o diretório de skills do seu agente
cp -r 32-skills/skills/sales-page-copy /caminho/para/o/diretorio/de/skills/

# 3. Reinicie ou inicie uma nova sessão do seu agente para a skill ser carregada
```

### Opção 2 — Instalação manual

1. Copie a pasta da skill desejada (ex.: `skills/sales-page-copy/`) para o diretório de skills do seu agente.
2. O arquivo `SKILL.md` dentro da pasta contém as instruções que o agente deve seguir.
3. Para usar sem instalação, basta colar o **Prompt de Utilização** acima e informar a skill no lugar de `[NOME_DA_SKILL]`.

### Opção 3 — Instalando todas as 32 skills

```bash
git clone https://github.com/wonecosystem/32-skills.git
cp -r 32-skills/skills/* /caminho/para/o/diretorio/de/skills/
```

> ⚠️ **Dica:** instale apenas as skills que você realmente usa — isso mantém o contexto do agente enxuto e melhora a qualidade das respostas.

---

## Estrutura do Repositório

```
32-skills/
├── README.md
└── skills/
    ├── ad-copy-variants/SKILL.md
    ├── bio-writer/SKILL.md
    ├── blog-seo-writer/SKILL.md
    ├── ... (demais skills)
    └── whatsapp-scripts/SKILL.md
```

Cada skill é uma pasta contendo um arquivo `SKILL.md` com as instruções de atuação, frameworks e exemplos práticos.

---

## Ecossistema Won

- **Won Pay** — Pagamentos Pix Simplificado para Gateways Inteligentes → https://wonpay.com.br
- **Won Hub** — Plataforma multimodal que conecta Infoprodutores e Sellers a Clientes de forma automática → https://wonhub.net
- **Baixe mais de 2300 skills** → https://skills.wonhub.net
