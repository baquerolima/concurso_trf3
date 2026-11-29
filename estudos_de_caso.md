# Estudos de caso — treino da prova discursiva
Analista Judiciário – Análise de Sistemas de Informação (TRF3, Edital 01/2026)
 
## O que o edital estabelece
- A prova discursiva é um estudo de caso com **1 questão prática** sobre os Conhecimentos Específicos, respondida por escrito (itens 9.26 e 9.37).
- **Limite máximo de 30 linhas**; ultrapassar implica perda de pontos (item 9.26.2.2).
- Prova **manuscrita**; o rascunho não é considerado na correção, e só vale o campo da resposta definitiva (itens 9.26.2.3, 9.34 e 9.35).
- Critérios de correção (item 9.38): conhecimento e capacidade teórico-prática; precisão, clareza, coerência e objetividade; organização do texto; análise e síntese dos fatos; correção gramatical; raciocínio; fundamentação; consistência; interpretação e exposição.
- Só são corrigidas as discursivas dos habilitados mais bem classificados na objetiva. Para Análise de Sistemas de Informação, o corte é a 100ª posição, com empates, além dos candidatos com deficiência, negros ou pardos, indígenas e quilombolas habilitados (item 9.26.2.4). A objetiva, portanto, é o filtro; a discursiva só pesa para quem passa por ele.
- Conferir os Capítulos 10 e 11 do edital para pontuação e nota mínima.
## Protocolo de treino
- **Tempo-alvo: 45 minutos**, cronometrados e sem consulta (leitura e esqueleto: 10 min; redação: 35 min).
- Escreva à mão, em folha pautada, **respeitando 30 linhas**.
- Estrutura sugerida: diagnóstico do caso (3 a 4 linhas) → fundamentação normativa e conceitual (7 a 9) → proposta (10 a 12) → riscos, controles e trade-offs (4 a 5) → conclusão (2).
- Não copie trechos do enunciado; interprete e sintetize.
- Nos dias de mini-caso, reduza o aquecimento diário para cerca de 15 minutos.
- Depois, transcreva ou fotografe a resposta e envie no chat para correção.
## Checklist antes de enviar
- [ ] Respondi todos os itens do comando, na ordem?
- [ ] Cada recomendação está justificada com base no caso, e não apenas citada?
- [ ] Usei normas, frameworks e conceitos com precisão, sem listar siglas soltas?
- [ ] Apontei riscos e trade-offs?
- [ ] Fechei em 30 linhas ou menos?
- [ ] Revisei concordância, pontuação e coesão?
---
 
## Caso 1 — Governança e contratação
**Data sugerida:** qui 03/12/2026 (ao fim do Bloco 6) · **Blocos mobilizados:** 7, 8, 9 e 6
 
**Cenário.** Um tribunal federal enfrenta, há dois anos, queixas recorrentes das unidades judiciárias quanto à lentidão no atendimento de demandas de TI. As solicitações chegam por e-mail e telefone, sem registro único nem critérios de priorização. Incidentes graves no sistema processual se repetem, e as soluções adotadas são apenas paliativas. O Plano Diretor de TI vigente foi elaborado antes da revisão do planejamento estratégico institucional e deixou de ser usado como referência. Para ampliar a capacidade de entrega, a Secretaria de TI pretende contratar uma fábrica de software, mas ainda não dispõe de estudo consolidado das necessidades. A Presidência determinou que a Secretaria apresente proposta que restabeleça o alinhamento entre a TI e a atividade jurisdicional e prepare a contratação de forma regular.
 
**Comando.** Na condição de Analista Judiciário – Análise de Sistemas de Informação, elabore, em até 30 linhas, uma proposta que:
- (a) indique como restabelecer o alinhamento entre o planejamento de TI e o planejamento estratégico institucional, apontando instrumentos de planejamento e um framework de governança aplicáveis;
- (b) estabeleça práticas de gestão de serviços e de gestão de riscos capazes de tratar a priorização das demandas e a recorrência dos incidentes;
- (c) descreva os principais artefatos e cuidados da fase de planejamento da contratação, à luz da legislação de licitações e contratos.
---
 
## Caso 2 — Da necessidade ao desenho da solução
**Data sugerida:** dom 06/12/2026 (ao fim do Bloco 12) · **Blocos mobilizados:** 10, 11 e 12
 
**Cenário.** Um tribunal federal mantém, há cerca de quinze anos, um sistema monolítico que controla a nomeação e o pagamento de peritos e demais auxiliares da Justiça. O sistema foi desenvolvido por equipes anteriores, tem regras de negócio pouco documentadas e compartilha o mesmo banco de dados com outros quatro sistemas, de modo que qualquer alteração gera efeitos colaterais imprevisíveis. Há três demandas simultâneas: integrar o sistema, em tempo real, a uma solução de pagamentos de outro órgão público; suportar picos de acesso no fechamento mensal; e permitir a implantação de novas regras de negócio em prazo curto. A equipe de TI é pequena e não pode interromper o serviço.
 
**Comando.** Elabore, em até 30 linhas, um texto que:
- (a) explique como levantar e documentar os requisitos e os processos de negócio do sistema, indicando técnicas e notações adequadas;
- (b) proponha a estratégia arquitetural de modernização, justificando a escolha entre manter uma estrutura monolítica modular ou migrar para microsserviços, indicando princípios de projeto, o modelo de integração por APIs e a pertinência do uso de computação em nuvem;
- (c) apresente os principais riscos e trade-offs da estratégia escolhida e como mitigá-los.
---
 
## Caso 3 — Segurança e entrega contínua
**Data sugerida:** seg 14/12/2026 (ao fim do Bloco 17) · **Blocos mobilizados:** 3, 15, 16 e 17
 
**Cenário.** Um tribunal federal disponibilizou um portal de serviços para advogados, peritos e jurisdicionados, com cadastro e autenticação próprios. Uma auditoria interna apontou: senhas armazenadas com mecanismo de proteção considerado fraco; ausência de testes de segurança no processo de desenvolvimento; implantações manuais, demoradas e sem rastreabilidade; e tratamento de dados pessoais sem mapeamento formal das finalidades. A Secretaria de TI pretende, ainda, permitir que o usuário acesse o portal com credenciais mantidas por um provedor de identidade externo e ampliar a frequência das entregas sem aumentar o risco.
 
**Comando.** Elabore, em até 30 linhas, um texto que:
- (a) proponha o modelo de autenticação e autorização do portal, justificando os protocolos e a abordagem de federação de identidade;
- (b) descreva um pipeline de integração e entrega contínuas com controles de segurança e estratégia de testes;
- (c) indique as medidas necessárias para adequar o tratamento de dados pessoais à legislação e alinhar a solução às diretrizes de segurança cibernética do Poder Judiciário.
---
 
## Caso 4 — Integrador: IA e plataforma judicial
**Data sugerida:** ter 15/12/2026 (ao fim do Bloco 18) · **Blocos mobilizados:** 18 e todos os de tecnologia (7 a 17)
 
**Cenário.** Um tribunal federal planeja um projeto-piloto de inteligência artificial generativa para apoiar servidores na sumarização de peças processuais e na triagem de petições, com integração ao sistema de processo eletrônico adotado pelo Judiciário. A área de TI foi pressionada a utilizar um serviço comercial de modelo de linguagem hospedado fora do ambiente do tribunal, por ser a opção mais rápida. A gestão manifesta preocupação com o sigilo e os dados pessoais contidos nos documentos, com respostas incorretas geradas pelo modelo, com a rastreabilidade das decisões apoiadas pela ferramenta e com a duplicação de esforços, já que outros tribunais podem ter iniciativas semelhantes. A equipe disponível é limitada.
 
**Comando.** Elabore, em até 30 linhas, um texto que:
- (a) proponha a estratégia de integração do piloto à plataforma judicial e critérios para reutilização de soluções entre tribunais, incluindo a decisão sobre onde hospedar e operar o modelo;
- (b) estruture a governança e a gestão de riscos do piloto, contemplando segurança da informação, proteção de dados e qualidade das respostas;
- (c) defina indicadores de sucesso e uma abordagem de entrega e escalonamento da solução.
---
 
## Registro de correções
Preencher após cada correção, indicando o tópico da ementa em que houve lacuna.
 
| Caso | Data da resposta | Nota estimada (0 a 10) | Lacunas e tópico da ementa |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
 
