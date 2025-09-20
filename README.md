# Sistema de Agendamento Modernizado (Reconstrução de Projeto Legado)

> 🚧 **Status:** Em Desenvolvimento

## 📄 Sobre o Projeto

Este projeto é uma reconstrução completa ("do zero") de um sistema de agendamento legado. A aplicação original, embora funcional, apresentava desafios significativos de manutenção e escalabilidade devido a práticas de código antigas (código PHP misturado com HTML, JavaScript embutido, falta de um padrão de arquitetura claro).

A jornada de análise do sistema antigo serviu como o melhor documento de requisitos possível, revelando pontos de complexidade desnecessária e oportunidades de melhoria. A decisão de reconstruir foi tomada para aplicar princípios modernos de engenharia de software, resultando em uma solução mais limpa, eficiente e agradável de se manter.

Este repositório documenta a jornada de transformar um código complexo e antigo em uma aplicação moderna e "caprichada".

## 🎯 Objetivos Principais

* **Simplicidade e Clareza:** Refatorar a lógica de negócio para ser mais simples e direta.
* **Boas Práticas:** Utilizar um padrão de arquitetura moderno (MVC), com clara separação de responsabilidades (backend, frontend, banco de dados).
* **Experiência do Usuário (UX):** Criar uma interface intuitiva e reativa, fornecendo feedback claro ao usuário.
* **Portfólio e Aprendizado:** Servir como um case prático de refatoração, modernização de sistemas e aplicação de tecnologias atuais do ecossistema PHP.

## ✨ Funcionalidades Planejadas

* [ ] Autenticação de usuários.
* [ ] Exibição de um calendário com as datas disponíveis para agendamento.
* [ ] Carregamento dinâmico de horários disponíveis ao selecionar uma data, sem recarregar a página.
* [ ] Interface para desabilitar visualmente os horários já ocupados.
* [ ] Destaque visual da data/horário selecionado pelo usuário.
* [ ] Formulário de finalização de agendamento.
* [ ] (Futuro) Painel administrativo para gerenciamento de vagas e horários.

## 🛠️ Tecnologias Utilizadas

Este projeto foi construído com um conjunto de ferramentas modernas e eficientes do ecossistema PHP:

* **Backend:** PHP 8.3+ / Laravel 12
* **Frontend:** Blade / Tailwind CSS / Alpine.js
* **Banco de Dados:** MySQL
* **Ambiente de Desenvolvimento:** Laragon
* **Controle de Versão:** Git / GitHub
* **Gerenciador de Dependências:** Composer / NPM

## 🚀 Como Executar o Projeto Localmente

Para rodar este projeto em seu ambiente local, siga os passos abaixo.

```bash
# 1. Clone o repositório
git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)

# 2. Navegue até a pasta do projeto
cd nome-do-projeto

# 3. Instale as dependências do PHP
composer install

# 4. Instale as dependências do Node.js
npm install

# 5. Compile os assets do frontend
npm run dev

# 6. Crie uma cópia do arquivo de ambiente
cp .env.example .env

# 7. Gere a chave da aplicação
php artisan key:generate

# 8. Configure seu arquivo .env com os dados do seu banco de dados
# Ex: DB_DATABASE=agendamentos, DB_USERNAME=root, DB_PASSWORD=

# 9. Execute as migrations para criar as tabelas no banco
php artisan migrate

# 10. Se estiver usando Laragon, acesse a URL automática (ex: [http://nome-do-projeto.test](http://nome-do-projeto.test))
```
