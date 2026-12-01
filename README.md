# AcessiIA — Gestão de Acessibilidade

Projeto Integrador do curso Técnico em Desenvolvimento de Sistemas.

**Acesse o sistema:** https://tafne2300.github.io/gest-o-de-acessibilidade-/

## Sobre o projeto

O AcessiIA é um sistema web que ajuda uma instituição a organizar cadastros, registrar barreiras de acessibilidade e transformar essas informações em prioridades de melhoria.

## Objetivo

Apoiar a equipe na identificação e no acompanhamento de barreiras, contribuindo para um ambiente mais inclusivo.

## Funcionalidades

- Login do gestor
- Painel (dashboard) com indicadores
- Cadastro de pessoas, com busca, filtros e paginação
- Registro de barreiras, com busca e filtros por tipo e prioridade
- Sugestão automática de prioridade e ação para cada barreira
- Visualização das solicitações
- Gráfico de barreiras por categoria
- Exportação dos cadastros em CSV

> A análise assistida usa regras de palavras-chave escritas em JavaScript. Ela não é um modelo de inteligência artificial conectado e precisa de revisão humana.

## Tecnologias utilizadas

| Tecnologia | Uso |
|---|---|
| HTML | Estrutura das páginas |
| CSS | Aparência e adaptação a telas menores |
| JavaScript | Funcionamento do sistema |
| Supabase (PostgreSQL) | Banco de dados e autenticação |
| GitHub Pages | Hospedagem do sistema |

## Banco de dados

| Tabela | O que guarda |
|---|---|
| `usuarios` | Pessoas cadastradas, necessidade de acessibilidade, preferência de apoio e status |
| `barreiras` | Local, descrição, tipo, prioridade e status |
| `solicitacoes` | Título, prioridade e status |

As regras de segurança do banco (Row Level Security) permitem o acesso aos dados somente ao gestor autenticado.

## Como usar

1. Abra o link do sistema.
2. Entre com o acesso de demonstração:
   - E-mail: `gestor@acessia.demo`
   - Senha: `AcessiA2026!`
3. Use o menu para navegar entre Dashboard, Barreiras, Solicitações, Cadastros e Relatórios.

## Aviso

Este é um protótipo acadêmico. Os dados de exemplo são fictícios. Não cadastre informações pessoais reais.

## Equipe

- Nome do integrante Lara Tafne
- Nome do integrante Sthefanny Lira
- Nome do integrante Micaelle Medeiros
- Nome do integrante Agatha Paz
- Nome do integrante Julia Azevedo

**Professor(a):** Clebér
**Escola:** SESI
