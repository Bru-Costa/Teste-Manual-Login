# Guia Prático: Testes Manuais do Início ao Fim

Este material apresenta de forma clara e acessível o processo completo de testes manuais, usando como exemplo uma das funcionalidades mais comuns: A página de login.

---

## 📋 Para quem é este material

Ideal para quem está começando na área de Qualidade de Software (QA) ou quer solidificar conhecimentos básicos.  
**Pré-requisitos:** Conhecimentos prévio sobre aplicações sobre WEB e noções básicas sobre testes de software.

---

## 🎯 O que são testes manuais

Testes manuais são realizados por uma pessoa que executa cada passo da verificação sem usar automação. 
O tester acompanha o comportamento do sistema e registra qualquer resultado diferente do esperado.

**Vantagens:**  
• Custo inicial baixo  
• Experiência próxima à do usuário real  

**Limitações:**  
• Velocidade menor que testes automatizados  
• Depende da atenção humana para evitar falhas  

---

## ⚖️ Diferenças entre Teste Manual e Automatizado

### Teste Manual:

**Como funciona:** Ações feitas manualmente (clicar, digitar, validar)  
**Melhor para:** Testes exploratórios, avaliação de usabilidade e funcionalidades em constante mudança  
**Pontos-chave:** Mais demorado, possibilidade de erro humano, não exige conhecimentos técnicos avançados  
**Exemplo:** Fazer login manualmente digitando e-mail e senha

### Teste Automatizado:

**Como funciona:** Executado por scripts e ferramentas  
**Melhor para:** Testes repetitivos, regressão e cenários com grande volume de dados  
**Pontos-chave:** Rápido, escalável, exige conhecimento em ferramentas como Selenium ou Cypress  
**Exemplo:** Script que preenche automaticamente os campos de login e verifica o redirecionamento

### Comparação resumida

| Aspecto          | Teste Manual              | Teste Automatizado         |
|------------------|---------------------------|----------------------------|
| Execução         | Feita por pessoa          | Feita por scripts          |
| Velocidade       | Mais lenta                | Muito rápida               |
| Custo inicial    | Baixo                     | Alto                       |
| Manutenção       | Baixa                     | Alta                       |
| Ideal para       | Testes pontuais           | Testes repetitivos         |

---

## 🔍 Entendendo os requisitos do login

Exemplo de requisitos para testar:

- Campos de e-mail e senha devem permitir entrada de dados  
- Ambos os campos são obrigatórios  
- Mensagens de erro devem aparecer em caso de falha  
- Login válido deve redirecionar para a página inicial  
- Botão "Entrar" só fica ativo quando os campos estão preenchidos corretamente  

---

## 📝 Criando casos de teste

**O que é:** Um documento que detalha o que testar, os passos e o resultado esperado.

**Estrutura básica:**  
- ID do caso  
- Título  
- Pré-condições  
- Passos para executar  
- Resultado esperado  
- Status (Aprovado / Reprovado / Bloqueado)

**Exemplo:**  
- **ID:** TC001  
- **Título:** Login com dados válidos  
- **Passos:**  
  1. Acessar a página de login  
  2. Inserir e-mail válido  
  3. Inserir senha válida  
  4. Clicar em "Entrar"  
- **Resultado esperado:** Redirecionamento para a página inicial

---

## 🚀 Executando os testes

- Realize os casos de teste definidos  
- Registre qualquer comportamento inesperado  
- Atualize o status de cada caso (Aprovado / Reprovado / Bloqueado)

---

## 🐞 Reportando problemas (bugs)

**Como reportar de forma eficiente:**  
- Descreva os passos para reproduzir o problema  
- Informe o comportamento esperado versus o comportamento real  
- Inclua imagens ou vídeos quando possível  
- Seja claro e objetivo

---

## 📊 Elaborando relatórios de teste

**O que é:** Um resumo dos testes realizados e seus resultados.

**Conteúdo essencial:**  
- Funcionalidade testada  
- Total de casos executados  
- Quantos passaram e quantos falharam  
- Principais problemas encontrados  
- Observações relevantes

**Ferramentas sugeridas:** Excel ou Google Sheets.

----

## 📁 Documentação:

### Login  

**Requisitos:** https://docs.google.com/spreadsheets/d/1-98digmap7bENdQmfZTlAq_rXK0XoYAaRt9GMU_dobg/edit?gid=0#gid=0

**Relatório:** https://docs.google.com/document/d/13chhQ5mpmU4Db6MQ1aHqi1n6v91K4rjq/edit

---
## Documentação Disponibilizada por:## https://www.youtube.com/watch?v=lLwK2ralQUA&list=PLeE4t9Tme9VI3X8vPYK55GuOqUL7t9iPP&index=3, *A hora do QA.* 

