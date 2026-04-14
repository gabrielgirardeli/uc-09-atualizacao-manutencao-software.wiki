# Manual do Desenvolvedor - v2.0

## 📱 Botão WhatsApp

* Link configurado:
  → https://wa.me/554832324545

* Número utilizado:
  → +55 48 3232-4545

* Como alterar:
  → Basta editar o `href` no código HTML:

```html
<a href="https://wa.me/SEUNUMERO">
```

---

## 🖼️ Galeria de Fotos

* Localização no código:
  → Seção `<section id="galeria">`

* Como adicionar uma nova imagem:
  → Copie e cole uma nova linha dentro do grid:

```html
<img src="imagens/nova-imagem.jpg" alt="Descrição do pet"
class="rounded-2xl shadow hover:scale-105 transition">
```

* Importante:
  → A imagem deve estar dentro da pasta `imagens/`

---

## 🎨 Estilos do Sistema

* Cores principais (Tailwind):

→ Amarelo principal: `bg-yellow-400`
→ Amarelo escuro: `bg-yellow-500` / `bg-yellow-600`
→ Texto padrão: `text-gray-700`
→ Fundo leve: `bg-yellow-50`

* Fonte utilizada:

→ `Nunito` (importada do Google Fonts)

```html
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
```

* Padrão geral:

→ Layout responsivo com Tailwind
→ Uso de `grid` e `flex`
→ Componentes com `rounded-2xl` e `shadow`
