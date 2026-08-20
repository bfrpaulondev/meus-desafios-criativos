# Desafio Criativo — Insights de Feedback de Clientes Bancários

## Objetivo

Este projeto apresenta a construção de um prompt para analisar feedbacks de clientes bancários com apoio de inteligência artificial. O foco é transformar comentários em informações úteis para a tomada de decisão, preservando a privacidade dos clientes e evitando conclusões sem evidências.

## Passo 1 — Definição da intenção

Quero que a IA analise feedbacks recebidos nos canais digitais de um banco, incluindo avaliações do aplicativo, registros do chat e respostas de pesquisas de satisfação, para identificar problemas recorrentes, elogios, riscos na jornada do cliente e oportunidades de melhoria.

O resultado será usado pelas equipes de Experiência do Cliente, Produtos Digitais, Atendimento e Operações para decidir quais problemas devem ser investigados e priorizados.

A entrega deve conter um resumo executivo, uma tabela de insights, recomendações práticas e uma lista das prioridades mais relevantes.

O resultado será considerado bom se for claro, rastreável aos comentários analisados, cuidadoso com dados sensíveis e útil para orientar ações concretas.

## Passo 2 — Contexto e restrições

**Contexto:** Os feedbacks estão relacionados ao aplicativo bancário, Pix, cartão de crédito, acesso à conta e atendimento por chat.

**Dados disponíveis:** A base pode conter um identificador anonimizado, data do registro, canal, produto ou serviço citado, texto do feedback, nota de satisfação de 1 a 5 e status de resolução.

**Critérios de análise:** Os feedbacks devem ser classificados por tema, produto, sentimento, urgência e impacto estimado na experiência do cliente. A análise também deve separar reclamações, elogios, sugestões e pedidos de ajuda.

**Cuidados e restrições:**

- Utilizar exclusivamente os dados fornecidos.
- Não inventar números, causas, tendências ou conclusões.
- Não reproduzir nomes, documentos, números de conta, cartões, telefones, endereços, credenciais ou outras informações pessoais e financeiras.
- Mascarar informações sensíveis encontradas nos comentários antes de apresentar qualquer exemplo.
- Não tratar correlação como causa comprovada.
- Informar quando a quantidade ou a qualidade dos dados não permitir uma conclusão confiável.
- Não recomendar decisões automáticas sobre crédito, fraude ou bloqueio de conta com base apenas nos comentários.
- Dar atenção especial a relatos de possível fraude, falha de segurança, indisponibilidade de serviço ou prejuízo financeiro, sem afirmar que o incidente foi confirmado.
- Usar linguagem simples, direta e orientada à tomada de decisão.

## Passo 3 — Prompt final

> Atue como analista de dados e experiência do cliente especializado no setor bancário.
>
> Sua tarefa é analisar a base de feedbacks fornecida sobre aplicativo bancário, Pix, cartão de crédito, acesso à conta e atendimento por chat. O objetivo é identificar temas recorrentes, problemas, elogios, sugestões, riscos na jornada do cliente e oportunidades de melhoria.
>
> **Contexto:** A análise será utilizada pelas equipes de Experiência do Cliente, Produtos Digitais, Atendimento e Operações para priorizar investigações e melhorias. Transforme comentários dispersos em insights claros e acionáveis, mantendo cada conclusão vinculada a evidências existentes na base.
>
> **Dados disponíveis:** A base poderá conter identificador anonimizado, data, canal, produto ou serviço citado, texto do feedback, nota de satisfação de 1 a 5 e status de resolução.
>
> **Instruções de análise:**
>
> 1. Verifique os campos recebidos, a quantidade de registros analisáveis, valores ausentes, duplicidades aparentes e limitações da base.
> 2. Classifique cada feedback por:
>    - tipo: reclamação, elogio, sugestão ou pedido de ajuda;
>    - tema e subtema;
>    - produto ou serviço;
>    - sentimento: positivo, neutro, negativo ou inconclusivo;
>    - urgência: baixa, média, alta ou crítica;
>    - impacto estimado: baixo, médio ou alto.
> 3. Considere como potencialmente críticos os relatos de possível fraude, exposição de dados, acesso indevido, indisponibilidade generalizada ou prejuízo financeiro. Trate-os como relatos a investigar, não como fatos confirmados.
> 4. Identifique padrões recorrentes, pontos de atrito, elogios, sugestões e possíveis relações entre tema, canal, nota e status de resolução.
> 5. Calcule quantidades e percentuais somente quando os dados permitirem. Informe sempre o total usado no cálculo.
> 6. Para cada insight, apresente uma evidência curta e anonimizada. Substitua informações pessoais ou financeiras por marcadores como `[NOME]`, `[DOCUMENTO]`, `[CONTA]` e `[CARTÃO]`.
> 7. Diferencie claramente fatos observados, interpretações e hipóteses que ainda precisam ser validadas.
> 8. Sugira ações práticas e indique a área responsável mais provável, o impacto esperado e uma prioridade. Não apresente diagnóstico técnico definitivo quando ele não puder ser comprovado pelos dados.
>
> **Formato da resposta:**
>
> - **Qualidade e limitações dos dados:** breve avaliação inicial.
> - **Resumo executivo:** no máximo cinco tópicos.
> - **Tabela de insights:** tema, categoria, produto ou canal, volume, sentimento predominante, urgência, evidência anonimizada, ação sugerida, área responsável e prioridade.
> - **Pontos positivos:** elogios e práticas que devem ser preservadas.
> - **Prioridades:** três ações mais importantes, justificadas por impacto, urgência e recorrência observados.
> - **Próximos passos:** investigações ou dados adicionais necessários.
>
> **Restrições:**
>
> - Use apenas os dados fornecidos.
> - Não invente valores, causas, padrões ou conclusões.
> - Não exponha nem repita dados pessoais, bancários ou sensíveis.
> - Não presuma que todos os comentários representam a totalidade dos clientes.
> - Não use os feedbacks para tomar decisões automáticas sobre crédito, fraude ou bloqueio de contas.
> - Se houver ambiguidade ou informação insuficiente, declare a limitação.
> - Use linguagem simples, objetiva e voltada para a tomada de decisão.
>
> **Base de feedbacks para análise:**
>
> ```
> [COLE AQUI OS DADOS OU COMENTÁRIOS ANONIMIZADOS]
> ```

## Como utilizar

1. Copie o prompt final.
2. Substitua o campo indicado pela base de feedbacks, preferencialmente já anonimizada.
3. Revise se não existem dados pessoais ou bancários expostos.
4. Execute o prompt na ferramenta de IA escolhida.
5. Valide os insights antes de utilizá-los em decisões reais.

## Resultado esperado

O prompt orienta a IA a produzir uma análise estruturada, baseada em evidências e útil para priorização, sem ignorar riscos de privacidade, segurança ou conclusões indevidas.
