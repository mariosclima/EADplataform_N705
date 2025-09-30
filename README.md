# Plataforma EAD – Comunidades de Fortaleza (N705)

## Sobre o Projeto

Este repositório corresponde à Etapa N705 - Planejamento Multiplataforma.  
É uma evolução do trabalho iniciado no N703, onde já foi implementada a API inicial.  
Agora, o foco está em documentar requisitos, arquitetura, banco de dados, API e protótipos.

## Problema e Justificativa

Muitas comunidades em Fortaleza ainda enfrentam dificuldades de acesso a cursos de capacitação.  
O sistema busca oferecer uma plataforma multiplataforma (web e mobile), democratizando o acesso à educação e promovendo inclusão digital.

## Objetivos

- Disponibilizar cursos online e presenciais para comunidades.  
- Permitir cadastro, login e matrícula de usuários.  
- Promover impacto social positivo, alinhado ao ODS 11.  

## Escopo do Projeto

- Incluído: autenticação, cadastro de cursos, matrículas, protótipo de app mobile.  
- Excluído: sistema de pagamento e integrações externas (futuro).  

## Visão Geral da Arquitetura

O sistema seguirá o modelo de arquitetura em camadas:  
- Frontend Web: React + Vite  
- Aplicativo Mobile: React Native (planejado)  
- Backend: Node.js + Express  
- Banco de Dados: PostgreSQL + Prisma ORM  

Diagrama de Arquitetura

![Arquitetura do Sistema](./docs/architecture/arquitetura.png)

---

## Modelo de Banco de Dados

Diagrama ER (Entidade-Relacionamento) 
![Modelo de Dados](./docs/database/diagrama_er.png)

## Tecnologias Propostas

- Node.js / Express  
- React + Vite (frontend web)  
- React Native (mobile)  
- PostgreSQL com Prisma ORM  
- Postman (testes de API)  

## Cronograma da Etapa 2 (N708)

- Semana 1 → Revisão de requisitos e protótipos  
- Semana 2 → Implementação inicial do backend  
- Semana 3 → Integração com frontend  
- Semana 4 → Testes e ajustes finais  

## Equipe

- Líder de Projeto / Coordenador – Mario Sergio Cordeiro Lima / 2327073  
- Analista de Requisitos – Thiago Ferreira e Silva / 2323802 
- Desenvolvedor 1 – Abner Ferreira Costa / 2323829 
- Desenvolvedor 2 – David Khauan Santos Lima / 2323791  
- Testador / QA – Matheus Ferreira de Queiroz Alves / 2323824  
- Documentador / Revisor – Diego Ferreira de Araújo / 2323743  
