# Agência de Viagens - Projeto Web

Plataforma web de uma agência de viagens fictícia, desenvolvida como projeto front-end estático. Permite busca de passagens, cadastro de usuários e visualização de promoções de destinos.

---

## Tecnologias Utilizadas

| Tecnologia | Uso |
|---|---|
| **HTML5** | Estrutura semântica das páginas (lang `pt-br`) |
| **CSS3** | Estilização com variáveis CSS, Flexbox, Grid e gradientes |
| **Google Fonts** | Fontes Fredoka (títulos) e Nunito (corpo de texto) |
| **Material Symbols** | Ícones do Google Material Design |

---

## Estrutura do Projeto

```
agencia_de_viagens/
├── page/
│   ├── home.html                  # Página principal com busca de passagens
│   ├── cadastro_usuario.html      # Cadastro de usuário
│   └── promo.html                 # Página de promoções
├── style/
│   ├── style.css                  # Estilos globais (header, footer, fontes)
│   ├── style-main.css             # Estilos da home
│   ├── cadastro.css               # Estilos do cadastro
│   └── promo.css                  # Estilos das promoções
├── js/
│   └── script.js                  # Scripts (em desenvolvimento)
└── img/                           # Imagens e assets do projeto
```

---

## Páginas

### Home (`home.html`)
- Banner promocional com até 40% OFF
- Seção de diferenciais: compra segura, parcelamento 12x, melhor preço e suporte 24h
- Formulário de busca de passagens com campos de origem, destino, datas, passageiros, tipo de transporte e classe

### Cadastro (`cadastro_usuario.html`)
- Formulário de criação de conta com campos: nome completo, e-mail, telefone, senha e confirmação de senha
- Aceite de termos de uso e política de privacidade

### Promoções (`promo.html`)
- Banners com gradientes e chamadas promocionais
- Cards de destinos em alta com preço original e preço promocional (ex: Fernando de Noronha)

---

## Design e Estilização

### Paleta de Cores
| Cor | Hex | Uso |
|---|---|---|
| Laranja | `#F97415` | Gradiente primário |
| Rosa | `#E92063` | Gradiente primário |
| Ciano | `#0DA2E7` | Gradiente secundário |
| Turquesa | `#22C3C3` | Gradiente secundário |
| Cinza Escuro | `#1D2530` | Fundo e textos |
| Cinza | `#6C7C93` | Textos secundários |

### Tipografia
- **Fredoka** — títulos e destaques
- **Nunito** — corpo de texto e formulários

### Layout
- Layouts responsivos com **Flexbox** e **CSS Grid**
- Variáveis CSS para consistência visual
- Efeitos de hover e foco nos inputs e botões

---

## Recursos Externos

- [Google Fonts](https://fonts.google.com/) — Fredoka e Nunito
- [Material Symbols](https://fonts.google.com/icons) — Ícones de interface

---

## Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/ezequiel-dawud/agencia_de_viagens.git
   ```
2. Abra o arquivo `page/home.html` no navegador.

> Não há dependências externas para instalar. O projeto é 100% front-end estático.

---

## Status do Projeto

- Front-end estático funcional
- JavaScript ainda em desenvolvimento
- Sem integração com back-end ou APIs
