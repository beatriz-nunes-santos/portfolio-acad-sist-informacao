# AgroConecta — Gestão inteligente para a agricultura familiar

**Disciplina:** Teoria Geral de Sistemas  
**Curso:** Sistemas de Informação — Universidade Federal Rural da Amazônia (UFRA), Campus Capitão Poço – PA  
**Professor:** Carlos Jean Ferreira de Quadros  
**Semestre:** 2026.1  
**Tipo de entrega:** projeto acadêmico em equipe — protótipo de aplicativo

## 1. Apresentação

O AgroConecta foi idealizado como uma ferramenta para apoiar pequenos produtores rurais na organização das informações de produção agrícola, finanças e estoque. O projeto parte do problema de registros feitos em cadernos ou de forma desorganizada, o que pode dificultar o acompanhamento de custos, produção e vendas.

**Slogan:** “Gestão inteligente para a agricultura familiar.”

## 2. Objetivo

Oferecer uma proposta de aplicativo simples para organizar dados da propriedade rural e apoiar a tomada de decisões do produtor.

## 3. Subsistemas representados

O documento do projeto descreve os seguintes módulos:

- **Autenticação:** cadastro, login, recuperação de senha e encerramento de sessão.
- **Interface:** telas e navegação entre as funcionalidades.
- **Banco de dados:** armazenamento de usuários, plantações, custos, produção, estoque, clientes, vendas e relatórios.
- **Plantio:** cadastro de culturas, datas, área plantada, colheitas e situação da produção.
- **Financeiro:** receitas, despesas, custos e lucro.
- **Estoque:** produtos, insumos, entradas, saídas e quantidades disponíveis.
- **Relatórios:** informações financeiras, produção mensal, custos por plantação e vendas.
- **Notificações:** lembretes de colheita, reposição de estoque, pagamentos pendentes e atualização da produção.

## 4. Fluxo e conceitos de Teoria Geral de Sistemas

O fluxo descrito no trabalho começa no login, segue para o dashboard e para o módulo escolhido pelo usuário. Os dados são cadastrados ou consultados, salvos no banco de dados e utilizados na geração de relatórios, com retorno ao dashboard.

O relatório organiza o sistema em:

- **Entradas:** dados de usuários, culturas, datas de plantio, área cultivada, despesas, receitas e movimentações de estoque.
- **Processos:** armazenamento, atualização de registros, cálculos financeiros, controle de estoque, organização de dados agrícolas, relatórios e verificação de datas para notificações.
- **Saídas:** relatórios financeiros e de produção, estoque atualizado, histórico de plantios, indicadores e notificações.
- **Feedback e controle:** confirmações, avisos de erro e alertas para situações como estoque baixo, pagamentos pendentes e datas próximas de colheita.

O documento também relaciona o projeto ao conceito de equifinalidade: o produtor pode chegar à consulta de informações de uma plantação pelo módulo Plantio ou por Relatórios.

## 5. Protótipo e telas

O trabalho apresenta wireframes de baixa fidelidade e uma versão final do protótipo. As telas documentadas incluem login, dashboard, cadastro de plantio, financeiro, estoque, relatórios, perfil e notificações.

**[Acessar o protótipo no Figma](https://www.figma.com/proto/EKdirzaID11X6L65PKRHMT/New-design-file--Community-?node-id=382-15&t=HyuoiROZXHk1ozIO-1)**

## 6. Reflexão crítica e limitações

O próprio relatório registra que o protótipo não contempla recursos de um sistema real, como integração meteorológica, geolocalização das propriedades, autenticação em dois fatores, sincronização em nuvem, funcionamento offline e compartilhamento de dados entre usuários.

A análise também aponta a importância de compreender as relações entre os módulos e fatores externos, como clima, mercado agrícola, sustentabilidade e necessidades dos produtores.

> **Escopo correto:** este trabalho é um protótipo acadêmico e uma modelagem conceitual. Não deve ser apresentado como aplicativo implementado, implantado ou em operação.

## 7. Autoria e créditos acadêmicos

Trabalho realizado em equipe por:

- Beatriz Nunes dos Santos
- Cezar Augusto Ribeiro do Nascimento
- Maria Raissa Santos Silva

Conforme relato de Beatriz Nunes dos Santos, ela idealizou o AgroConecta e realizou a concepção, modelagem, definição de funcionalidades, prototipação e documentação. Cezar Augusto Ribeiro do Nascimento e Maria Raissa Santos Silva participaram das respostas ao questionário acadêmico solicitado pelo professor. A entrega original foi em grupo e seus créditos são preservados.

[Acessar repositório oficial do projeto](https://github.com/beatriz-nunes-santos/AgroConecta) · [Autoria](https://github.com/beatriz-nunes-santos/AgroConecta/blob/main/AUTORIA.md) · [Contribuições](https://github.com/beatriz-nunes-santos/AgroConecta/blob/main/docs/CONTRIBUICOES.md).

## 8. Ferramentas e uso de inteligência artificial

O relatório registra o uso do ChatGPT como apoio à organização de ideias, revisão textual, descrição dos módulos, elaboração do documento e sugestões para o protótipo. Segundo a declaração do trabalho, o conteúdo gerado foi analisado, adaptado e revisado pelos integrantes.

## 9. Arquivos deste projeto

- Relatório acadêmico: manter uma cópia pessoal e publicar uma versão revisada apenas após remover dados pessoais e confirmar que a divulgação é permitida.
- Protótipo: link do Figma acima.
- Apresentação: adicionar quando a versão final estiver revisada para publicação.

## 10. Aprendizados

O projeto permitiu exercitar a identificação de um problema, a decomposição de um sistema em subsistemas, a descrição de entradas, processos e saídas, o desenho de fluxos e telas e a reflexão sobre feedback, controle e interdependência entre módulos.

---
*Portfólio acadêmico em construção. Este README resume o relatório do projeto e não substitui o documento entregue à disciplina.*


## Histórico de prototipação

[Figma Make — primeira versão](https://www.figma.com/make/Uaz4IRjzNbZI4GIZkiydps/Make-it-work?t=utCL7urkXAIBx8uj-20&fullscreen=1)

[Figma Design — versão entregue](https://www.figma.com/proto/EKdirzaID11X6L65PKRHMT/New-design-file--Community-?node-id=382-15&t=HyuoiROZXHk1ozIO-1)

[Diário de bordo e histórico técnico](https://github.com/beatriz-nunes-santos/AgroConecta/blob/main/docs/DIARIO-DE-BORDO.md).
