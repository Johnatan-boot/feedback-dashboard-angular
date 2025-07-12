# 📣 Feedback Dashboard (Angular 20)

Sistema interno de feedback corporativo desenvolvido com **Angular 20**, ideal para empresas que desejam receber, organizar e visualizar sugestões ou reclamações de seus colaboradores de forma simples, rápida e responsiva.

![Angular](https://img.shields.io/badge/angular-20-red.svg)
![Status](https://img.shields.io/badge/status-finalizado-green)
![Deploy Netlify](https://img.shields.io/badge/deploy-Netlify-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 🎯 Objetivo

Oferecer uma ferramenta leve e moderna para centralizar o envio de feedbacks por parte dos colaboradores, com listagem visual e painel administrativo, sendo ideal para **RH, TI, Facilities, Comunicação Interna** e outros departamentos.

---

## 🚀 Tecnologias Utilizadas

- ✅ Angular 20 (com Standalone Components e Signals)
- ✅ Angular Material
- ✅ TypeScript moderno
- ✅ SCSS
- ✅ JSON Mock API (sem backend)
- ✅ Deploy via Netlify

---

## 🖼️ Funcionalidades

| Funcionalidade               | Descrição                                                                 |
|-----------------------------|---------------------------------------------------------------------------|
| ✅ Envio de feedback         | Formulário validado com campos obrigatórios                               |
| ✅ Listagem de feedbacks     | Visualização dos feedbacks enviados, separados por setor                  |
| ✅ Roteamento interno        | Página de envio (`/`) e listagem (`/feedbacks`)                           |
| ✅ Simulação de banco        | Utilização de `assets/feedbacks.json` como fonte de dados simulada        |
| ✅ Deploy em produção        | Feito com Netlify, ideal para MVPs ou apresentações                      |

---

## 📸 Preview

| Formulário de Envio | Listagem de Feedbacks |
|---------------------|------------------------|
| ![form](docs/form.png) | ![list](docs/list.png) |

---

## 🛠️ Como Executar Localmente

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/feedback-dashboard-angular.git

# Acesse a pasta
cd feedback-dashboard-angular

# Instale as dependências
npm install

# Execute o servidor de desenvolvimento
ng serve

# Acesse em: http://localhost:4200
