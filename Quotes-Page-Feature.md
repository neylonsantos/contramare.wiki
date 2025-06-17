# 💬 Página de Frases (`quotes_page`)

A funcionalidade **Página de Frases** é um sistema especializado do Contramaré para publicação, exibição e gerenciamento de frases inspiradoras e citações, com layout e tratamento próprios.

## 📋 O que é a Página de Frases?

É uma funcionalidade completa que inclui:

- Layout especializado para frases (`quotes`)
- Sistema de filtragem por categoria "Frases"
- Exibição destacada de citações
- Tratamento especial para autor e contexto
- Página dedicada para listagem de frases

## ⚙️ Como Ativar/Desativar

A funcionalidade é controlada pela chave `quotes_page` no arquivo `_config.yml`:

```yaml
features:
  quotes_page: true  # true para ativar, false para desativar
```

> ⚠️ **Lembre-se**: Reinicie o servidor Jekyll após alterar o `_config.yml`

## 🔍 Estados da Funcionalidade

### ✅ **Quando ATIVADA**

- 🔗 Link "FRASES" aparece no menu principal
- 📄 Página `/quotes/` exibe todas as frases
- 📚 Posts da categoria "Frases" aparecem em listas
- 👁️ Posts individuais de frases são acessíveis
- 📊 Informações de autor e contexto são exibidas

### ❌ **Quando DESATIVADA**

- 🚫 Link "FRASES" é removido do menu
- 🔒 Página `/quotes/` mostra "em desenvolvimento"
- 👻 Posts da categoria "Frases" são ocultados
- 🛑 Posts individuais de frases mostram "indisponível"
- 📉 Estatísticas não incluem frases no total

## 📝 Como Criar uma Frase

### 1️⃣ **Crie um arquivo Markdown**

Crie um arquivo na pasta `_posts/quotes/` seguindo o padrão de nomenclatura:

```
YYYY-MM-DD-titulo-da-frase.markdown
```

Exemplo: `2023-07-15-o-tempo-nao-para.markdown`

### 2️⃣ **Adicione o Front Matter**

Use este template para o cabeçalho:

```yaml
---
layout: quotes
title: "O tempo não para"
quote: "O tempo é uma criança brincando, movendo peças num jogo. O reinado é da criança."
quote_author: "Heráclito"
categories: Frases
date: 2023-07-15
---

Contexto adicional ou explicação sobre a frase...
```

**Campos obrigatórios:**
- **layout**: Deve ser `quotes`
- **title**: Título da postagem
- **quote**: O texto da frase/citação
- **quote_author**: Autor da citação
- **categories**: Deve incluir `Frases`
- **date**: Data da publicação

**Campos opcionais:**
- **quote_context**: Contexto da citação (obra, ano, etc)
- **image**: Imagem associada à frase
- **description**: Descrição para SEO

### 3️⃣ **Conteúdo Adicional**

Após o front matter, você pode adicionar:
- Contexto adicional sobre a citação
- Explicação do significado
- Reflexão pessoal
- Informações históricas

Este conteúdo será exibido abaixo da citação principal.

## 🎨 Layout Especializado

A funcionalidade utiliza o layout `quotes` (definido em `_layouts/quotes.html`), que é otimizado para exibição de citações:

- Tipografia destacada para a frase
- Exibição proeminente do autor
- Estilização especial para citações longas e curtas
- Compartilhamento social otimizado para frases

## 🧩 Integração com o Sistema Modular

### **Mapeamento de Categoria**

A funcionalidade depende do mapeamento correto no `_config.yml`:

```yaml
category_feature_map:
  "Frases": "quotes_page"
```

### **Proteção na Página**

A página principal de frases (`pages/quotes.html`) implementa proteção:

```html
{% if site.features.quotes_page %}
  <!-- Conteúdo da página de frases -->
{% else %}
  {% include content_unavailable.html %}
{% endif %}
```

### **Proteção no Menu**

O menu de navegação (`_includes/header.html`) inclui verificação:

```html
{% if site.features.quotes_page %}
<li class="nav-item">
  <a class="nav-link" href="/quotes/">FRASES</a>
</li>
{% endif %}
```

## 💡 Personalização Avançada

### **CSS Personalizado**

O CSS para frases é carregado condicionalmente:

```html
<!-- _includes/head.html -->
{% if page.layout == "quotes" %}
  <link rel="stylesheet" href="/assets/css/quote.css">
{% endif %}
```

### **Formatação de Citações**

Para citações mais longas, use formatação markdown:

```markdown
---
layout: quotes
title: "Pensamento profundo"
quote: >-
  Esta é uma citação muito longa
  que se estende por múltiplas linhas
  e precisa de formatação especial para
  manter a legibilidade.
quote_author: "Autor Notável"
categories: Frases
---
```

### **Citações com Fontes Complexas**

Para fontes mais detalhadas:

```yaml
quote_author: "Friedrich Nietzsche"
quote_source: "Além do Bem e do Mal"
quote_year: "1886"
quote_context: "Aforismo 146"
```

## 📊 Listagem e Navegação

### **Página Principal de Frases**

A página principal (`pages/quotes.html`) exibe todas as frases filtradas:

```liquid
{% assign quotes = site.posts | where: "categories", "Frases" | posts_by_active_features %}
{% for quote in quotes %}
  <!-- Exibição da frase -->
{% endfor %}
```

### **Frases na Página Inicial**

Para destacar frases na página inicial:

```liquid
{% assign featured_quotes = site.posts | where: "categories", "Frases" | posts_by_active_features | limit: 3 %}
{% for quote in featured_quotes %}
  <!-- Exibição da frase em destaque -->
{% endfor %}
```

## 🛠️ Solução de Problemas

### **Frases não aparecem**

Verificações:
1. `quotes_page: true` no `_config.yml`
2. Post tem `categories: Frases` (case sensitive)
3. Mapeamento correto em `category_feature_map`
4. Layout é `quotes`

### **Formatação incorreta**

Verificações:
1. O campo `quote` está formatado corretamente
2. Não há caracteres especiais não escapados
3. Para citações longas, use `quote: >-`

### **Página "Em desenvolvimento"**

Indica que a funcionalidade está desativada. Para corrigir:
1. Mude `quotes_page: false` para `quotes_page: true` em `_config.yml`
2. Reinicie o servidor Jekyll

## 🔄 Próximos Passos

- Veja a [Página de Blog](Blog_Page_Feature.md) para comparação
- Aprenda a [criar funcionalidades customizadas](Custom_Features.md)
- Entenda a [estrutura técnica](Technical_Architecture.md) do sistema