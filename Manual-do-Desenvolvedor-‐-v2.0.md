# Manual do Desenvolvedor — Patas Felizes
**v2.0**

---

## Botão WhatsApp

**Link configurado**
**Número:** +55 48 3232-4545

**Como alterar o número:**
Edite o atributo `href` no HTML:

```html
<a href="https://wa.me/SEUNUMERO">
```

---

## Galeria de Fotos

**Localização no código:** `<section id="galeria">`

**Como adicionar uma nova imagem:**
Copie e cole o bloco abaixo dentro do grid da seção:

```html
<img src="imagens/nova-imagem.jpg" alt="Descrição do pet"
  class="rounded-2xl shadow hover:scale-105 transition">
```

> A imagem deve estar salva dentro da pasta `imagens/`.

---

## Estilos do Sistema

**Cores principais (Tailwind)**

| Uso | Classe |
|---|---|
| Amarelo principal | `bg-yellow-400` |
| Amarelo escuro | `bg-yellow-500` / `bg-yellow-600` |
| Texto padrão | `text-gray-700` |
| Fundo leve | `bg-yellow-50` |

**Fonte**
O projeto utiliza **Nunito**, importada do Google Fonts:

```html
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
```

**Padrões gerais**
- Layout responsivo com Tailwind CSS
- Estrutura baseada em `grid` e `flex`
- Componentes estilizados com `rounded-2xl` e `shadow`