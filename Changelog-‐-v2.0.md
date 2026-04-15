# Changelog — Patas Felizes

## [Unreleased]

---

## 🚀 Features

- **feat(whatsapp): adicionar botão flutuante de contato** ([#15](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/15))
  Implementado botão fixo com link direto via `wa.me`, permitindo comunicação rápida com o cliente sem sair da página.

- **feat(agendamento): criar formulário de agendamento online** ([#14](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/14))
  Adicionado formulário com campos de nome, serviço, data e horário. Estrutura semântica em HTML puro.

- **feat(galeria): implementar galeria de fotos responsiva** ([#13](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/13))
  Criada seção de galeria com grid responsivo via Tailwind (`grid md:grid-cols-3`) para exibição de imagens dos pets.

---

## 🐛 Bug Fixes

- **fix(nav): corrigir menu quebrado no mobile** ([#12](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/12))
  Layout do menu ajustado com classes Tailwind (`flex`, `md:flex-row`, `hidden`) para garantir responsividade em dispositivos móveis.

- **fix(servicos): preencher seção de serviços vazia** ([#11](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/11))
  Adicionados cards de serviços com estrutura em grid e estilização via Tailwind.

- **fix(form): corrigir atributos do formulário de contato** ([#10](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/10))
  Corrigidos atributos `id` e `for` desassociados e reestruturado o HTML do formulário para funcionamento correto.

- **fix(footer): atualizar ano do copyright** ([#9](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/9))
  Ano atualizado manualmente no footer para refletir o ano vigente.

- **fix(contato): substituir número de telefone placeholder** ([#8](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/8))
  Número fictício removido e substituído pelo número de contato válido do estabelecimento.

- **fix(contato): corrigir domínio do endereço de email** ([#7](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/7))
  Domínio incorreto `.com.rb` corrigido para `.com.br`.

- **fix(horario): padronizar horário de funcionamento** ([#6](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/6))
  Horário de funcionamento unificado em todas as seções da página, eliminando inconsistências.

- **fix(a11y): melhorar contraste do texto "Quem Somos"** ([#5](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/5))
  Classe de cor ajustada de `text-gray-300` para `text-gray-700`, atendendo critérios mínimos de contraste (WCAG AA).

- **fix(a11y): corrigir legibilidade do botão de agendamento** ([#4](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/4))
  Contraste do botão corrigido com fundo mais escuro e texto branco, garantindo leitura adequada.

- **fix(assets): corrigir caminhos das imagens** ([#3](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/3))
  Caminhos atualizados para o diretório correto `imagens/`, resolvendo falha no carregamento de todas as imagens da página.

- **fix(content): corrigir erros ortográficos no texto inicial** ([#2](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/2))
  Revisão textual completa da seção inicial com correção de erros de português.

- **fix(branding): corrigir nome do site** ([#1](https://github.com/gabrielgirardeli/uc-09-atualizacao-manutencao-software/issues/1))
  Nome do site ajustado para **Patas Felizes** em todos os pontos da interface.