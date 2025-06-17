# 🚀 Guia de Início Rápido

Este guia fornece instruções simplificadas para começar a usar o **Sistema de Funcionalidades Modulares** do Contramaré rapidamente.

## 📋 Configuração Inicial

### 1️⃣ **Clonar o Repositório**

```bash
git clone https://github.com/neylonsantos/contramare.git
cd contramare
```

### 2️⃣ **Instalar Dependências**

```bash
bundle install
```

### 3️⃣ **Executar Localmente**

```bash
bundle exec jekyll serve
```

Acesse o site em: `http://localhost:4000`

## 🔄 Ativação de Funcionalidades

O Contramaré permite ativar ou desativar seções inteiras do site com uma única linha de código.

### **Editar Configuração**

Abra o arquivo `_config.yml` e localize a seção `features`:

```yaml
# Controle de funcionalidades
features:
  quotes_page: false    # Frases inspiradoras
  blog_page: true       # Blog principal
  contact_page: true    # Página de contato
  about_page: true      # Página sobre
```

### **Ativar uma Funcionalidade**

Para ativar a página de frases, mude o valor para `true`:

```yaml
features:
  quotes_page: true    # Agora está ativada!
```

### **Reiniciar o Servidor**

Alterações no `_config.yml` requerem reiniciar o servidor:

```bash
# Pressione Ctrl+C para parar o servidor atual
bundle exec jekyll clean
bundle exec jekyll serve
```

## 📝 Criando Conteúdo

### **Novo Post de Blog**

1. Crie um arquivo em `_posts/` seguindo a convenção de nomenclatura:
   ```
   YYYY-MM-DD-titulo-do-post.markdown
   ```

2. Use o template SEO otimizado:
   ```yaml
   ---
   layout: post
   title: "Título do Post"
   description: "Descrição para SEO (150-160 caracteres)"
   image: '/assets/uploads/post_images/imagem-destaque.jpg'
   categories: Reflexões
   tags: [reflexão, crescimento]
   date: 2023-08-15 10:00:00 -0300
   ---

   Conteúdo do post aqui...
   ```

### **Nova Frase Inspiradora**

1. Crie um arquivo em `_posts/quotes/` com a nomenclatura correta:
   ```
   YYYY-MM-DD-titulo-da-frase.markdown
   ```

2. Use o template especializado para frases:
   ```yaml
   ---
   layout: quotes
   title: "Título da Frase"
   quote: "Texto da citação aqui..."
   quote_author: "Nome do Autor"
   categories: Frases
   date: 2023-08-15
   ---

   Contexto adicional sobre a frase (opcional)
   ```

## 🧩 Funcionalidades Principais

### **Página de Frases** (`quotes_page`)

Controle o sistema de frases inspiradoras:

```yaml
features:
  quotes_page: true  # Ativa o sistema de frases
```

**Resultado quando ativado:**
- Link "FRASES" aparece no menu
- Frases aparecem em listas de posts
- Posts individuais de frases ficam acessíveis

### **Página de Blog** (`blog_page`)

Controle o sistema principal de blog:

```yaml
features:
  blog_page: true  # Ativa o sistema de blog
```

**Resultado quando ativado:**
- Link "BLOG" aparece no menu
- Posts do blog aparecem na página inicial
- Categorias e tags funcionam normalmente

## 📚 Filtragem de Posts

O sistema filtra automaticamente posts baseado nas funcionalidades ativas:

```liquid
<!-- Filtra posts por funcionalidades ativas -->
{% assign filtered_posts = site.posts | posts_by_active_features %}

<!-- Exibe apenas posts filtrados -->
{% for post in filtered_posts limit:3 %}
  <h3>{{ post.title }}</h3>
  <p>{{ post.excerpt }}</p>
{% endfor %}
```

## 🎨 CSS Condicional

CSS é carregado automaticamente conforme necessário:

1. **CSS Global** (sempre carregado):
   - `header.css`, `main.css`, `footer.css`

2. **CSS por Layout**:
   - Para posts: `post.css`
   - Para frases: `quote.css`

3. **CSS Customizado**:
   ```yaml
   ---
   layout: page
   custom_css:
     - "/assets/css/meu-estilo.css"
   ---
   ```

## 🚀 Deploy Rápido

Para publicar alterações:

```bash
# Commit das alterações
git add .
git commit -m "Descrição das alterações"

# Push para o repositório
git push origin main
```

O site será automaticamente publicado via GitHub Pages.

## ✅ Verificação

Para verificar se tudo está funcionando:

1. Confira se os links no menu correspondem às funcionalidades ativas
2. Teste as páginas protegidas (devem mostrar mensagem quando desativadas)
3. Verifique se os posts aparecem apenas quando suas categorias estão ativas

## 🔗 Próximos Passos

- [Sistema Modular](System_Overview.md) - Entenda completamente o sistema modular
- [Mapeamento de Categorias](Category_Feature_Mapping.md) - Conecte categorias às funcionalidades
- [Filtragem de Posts](Post_Filtering.md) - Explore o sistema de filtragem em detalhes
- [SEO Guide](SEO_Guide.md) - Otimize seu conteúdo para buscadores