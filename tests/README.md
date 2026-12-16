# 🧪 Ambiente de Testes de Componentes (`src/tests/`)

Esta pasta funciona como um **ambiente isolado de visualização e estilização (sandbox)** para os componentes reutilizáveis do projeto **Dados Livres 2.0**.

---

## 🎯 Por que esta pasta existe?

Os arquivos localizados em `src/components/` (`header.html` e `footer.html`) são **fragmentos HTML parciais** projetados para serem injetados dinamicamente nas páginas principais via JavaScript.

Por serem apenas trechos de código (sem a estrutura base de documento como `<!DOCTYPE html>`, `<head>` e importações de folhas de estilo), não é possível renderizá-los diretamente no navegador com o CSS aplicado. Para evitar modificar ou desorganizar o `index.html` principal durante o desenvolvimento, utilizamos `src/tests/index.html` como vitrine controlada para:

* Testar e ajustar o CSS (`src/css/global.css`) aplicado aos componentes isolados.
* Validar responsividade e alinhamentos antes da injeção dinâmica via JS.
* Garantir que alterações visuais nos componentes não quebrem o layout das páginas principais.

---

## 📂 Estrutura Relacionada

```text
src/
├── components/         # Fragmentos HTML reutilizáveis (injetados via JS)
│   ├── footer.html
│   └── header.html
├── css/
│   └── global.css      # Estilos globais e dos componentes
├── js/                 # Scripts responsáveis pela injeção no DOM
├── pages/              # Páginas internas da aplicação
└── tests/              # Ambiente isolado de testes visuais
    ├── index.html      # Página base com <head> e CSS linkado para testar os fragmentos
    └── README.md       # Documentação desta pasta