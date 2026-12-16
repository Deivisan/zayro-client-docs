# Zayro | Revisão do acervo de documentação

**16/12/2026 · Base anterior ao relatório:** [`58051e3`](https://github.com/Deivisan/zayro-client-docs/tree/58051e35bd8d323746bbf96da93cd4bc298c87c6), `main`, de 13/07/2026.

**Decisão recomendada: manter o histórico remoto e revisar os pontos de entrada antes de decidir pelo arquivamento.** Quem precisa entender a jornada do candidato encontra aqui uma especificação legível. Quem precisa saber se uma reserva foi processada de ponta a ponta não encontra essa prova nesta árvore. A distinção importa porque a mesma palavra, “reserva”, aparece tanto na seleção de horário como na confirmação após o pagamento.

O clone de referência ocupava **360 KiB**. Retirá-lo pouparia pouco espaço; faz sentido por organização, se nenhum processo depender dele. Não há motivo técnico para excluir o histórico porque a documentação ficou alguns meses sem receber alterações.

## 1. O que este repositório permite reconstruir

A [visão geral](01-visao-geral.md) apresenta o MVP de uma plataforma para conectar candidatos a instrutores de direção. O documento de [regras e escopo](03-regras-e-escopo.md) separa o que entrou no recorte inicial do que ficou para outra fase. A [especificação resumida](05-especificacao-mvp.md) fornece os pontos de decisão: escolher a categoria, conferir a disponibilidade, aceitar os termos e receber a confirmação da reserva após a aprovação do pagamento.

| Pergunta para uma retomada | Melhor referência inicial | O que ainda precisa de evidência |
|---|---|---|
| Qual problema a primeira versão pretendia resolver? | [Visão geral](01-visao-geral.md), itens “Objetivo” e “Fora desta fase” | Se a prioridade continua a mesma na versão em uso. |
| Que telas fazem parte da jornada? | [Fluxo do candidato](02-fluxo-do-cliente.md) e [README](../README.md), seção “Jornada detalhada” | A correspondência entre a etapa de negócio e a tela real. |
| Quando a agenda passa a estar reservada? | [Regras](03-regras-e-escopo.md), linha 10, e [especificação](05-especificacao-mvp.md), linhas 40 a 42 | Comportamento com atraso, recusa, repetição e perda de disponibilidade. |
| Como a interface deveria comunicar estado? | [Identidade visual](04-identidade-visual.md) e seção de erros do README | Legibilidade e ações disponíveis em tela pequena, inclusive fora do caminho de sucesso. |
| O que estava planejado e o que foi validado? | [Roadmap público](06-roadmap-publico.md) e [registro de execução](07-roadmap-execucao.md) | Versão, data e resultado de cada verificação funcional posterior. |

Na base analisada há **17 arquivos**: 16 Markdown, totalizando 104.904 bytes, e uma imagem PNG de 14.513 bytes. Os 119.417 bytes de conteúdo não incluem metadados nem a história do Git. Os documentos descrevem uma arquitetura-alvo com Flutter e Dart, Riverpod para estado, GoRouter para navegação, Firebase e Material 3. Não há nesta árvore projeto executável, manifesto de dependências, código das telas ou suíte do aplicativo para confirmar essas escolhas. As versões citadas descrevem um plano datado; não são instruções de instalação atualizadas.

## 2. Como o acervo evoluiu

A consulta das branches remotas encontrou apenas `main`. O histórico alcançável até a base contém **31 commits, sem merges, em seis datas**. As datas abaixo são as de registro dos commits, com o fuso gravado no Git. Não havia tags ou releases do repositório na consulta. O último registro anterior à revisão foi em julho, 156 dias corridos entre as datas de 13/07 e 16/12. Esta revisão é uma atualização documental e não deve ser contada como retomada do produto.

| Data em 2026 | Commits | Arquivos ao fim do dia | O que mudou |
|---|---:|---:|---|
| 26/05 | 6 | 9 | Base inicial em `43dd193`: README e seis guias. Revisões de apresentação, índice e imagem até `b66552d`. |
| 09/06 | 1 | 11 | `e40f894` adicionou o roteiro de execução e ampliou as referências das páginas de entrada. |
| 15/06 | 7 | 11 | Sete ajustes concentrados em um único documento de apoio. Não houve atualização dos guias numerados. |
| 24/06 | 1 | 12 | `ad5b66c` incorporou os termos e alterou o índice. |
| 10/07 | 2 | 14 | `9ac9933` e `f05b8fa` acrescentaram os textos de privacidade e exclusão de conta. O índice não mudou nessa data. |
| 13/07 | 14 | 17 | A documentação complementar de fluxo e operação cresceu. README, índice e guias numerados permaneceram como estavam. |

**Os guias não acompanharam a última rodada de alterações.** Os guias 01 a 06 foram alterados pela última vez em 26/05. O README e o guia 07 pararam em 09/06; o índice, em 24/06. Já a árvore continuou mudando até 13/07. Dos 31 commits, 14 ocorreram no último dia, sem sincronizar essas páginas de entrada. A data da branch não serve como data de revisão de cada regra.

Para comparar com uma versão futura, separar três eventos: mudança de requisito, atualização de um resumo e apresentação de uma evidência de entrega. Só a primeira muda o que deveria acontecer; só a última demonstra o que aconteceu em uma versão específica.

## 3. Coerência da jornada e das regras

### 3.1. Treze etapas no resumo, catorze no detalhamento

A tabela do README, linhas 100 a 116, o guia 02 e o fluxo do guia 05 têm 13 etapas. Os subtítulos detalhados do README, linhas 120 a 319, vão até 14. A diferença começa depois da quantidade de aulas: o detalhamento separa a consulta de valor em um item próprio.

| Ação | Resumo | Detalhamento |
|---|---:|---:|
| Escolher quantidade | 8 | 8 |
| Conferir valor | Sem número próprio | 9 |
| Escolher datas | 9 | 10 |
| Revisar pedido | 10 | 11 |
| Aceitar termos | 11 | 12 |
| Pagar | 12 | 13 |
| Ver confirmação | 13 | 14 |

O efeito prático é simples: “falha na etapa 12” pode significar duas coisas. A próxima revisão deve decidir se a conferência de valor é uma tela ou uma subetapa. Se for uma subetapa, identificá-la como 8a preserva a numeração curta. Em ambos os casos, usar nomes estáveis como `selecionar_datas`, `aceitar_termos` e `confirmar_reserva` nas evidências de teste. O número deve servir à leitura, não à identificação do requisito.

### 3.2. Selecionar um horário ainda não confirma uma reserva

No [guia 02](02-fluxo-do-cliente.md), linha 17, o objetivo da escolha de datas usa o verbo “reservar”. No encerramento do mesmo documento, linha 76, a reserva ocorre após aprovação. A regra converge no README, linha 317, e nos guias 03 e 05. A divergência é de linguagem; sem o aplicativo não se pode concluir que há uma falha de implementação.

**Redação proposta para a etapa de escolha:** “Selecionar horários disponíveis para conferir no pedido.” Reservar “reserva confirmada” para o resultado final. Se existir um bloqueio temporário anterior ao pagamento, documentar duração, renovação e expiração em separado. A revisão não presume que esse bloqueio exista.

A tabela abaixo é uma proposta de aceite para a próxima validação. Nenhum cenário foi executado.

| Cenário | Resultado esperado para a pessoa | Prova mínima a registrar |
|---|---|---|
| Quantidade abaixo do mínimo descrito | Exibir a regra e permitir corrigir sem perder o restante da seleção. | Estado anterior e estado após a correção. |
| Horário selecionado e termos ainda não aceitos | Permitir rever o resumo. Não apresentar a agenda como confirmada. | Transição de tela e estado do pedido. |
| Retorno de pagamento ainda indefinido | Mostrar que a confirmação está pendente e oferecer consulta ao mesmo pedido. | Estado após sair e voltar à tela. |
| Recusa ou expiração | Explicar o ocorrido e indicar como tentar novamente, sem confirmação indevida. | Mensagem, ação disponível e situação final da agenda. |
| Aprovação comunicada mais de uma vez | Mostrar uma única confirmação para o pedido e uma única reserva correspondente. | Contagem de reservas antes e depois da repetição. |
| Horário deixa de estar disponível durante a operação | Não mostrar sucesso contraditório. Definir antes da homologação como resolver o pedido e comunicar a decisão. | Resultado visto pelos dois lados, sem dados pessoais nas evidências. |

Os últimos casos são critérios sugeridos, não uma descrição de política financeira. O próprio README já enumera erro de conexão, pagamento recusado, expiração e conflito de horário. Falta ligar cada mensagem à ação que permite continuar sem repetir o pedido por engano.

## 4. Navegação: o que se encontra a partir da capa

A verificação estática normalizou os caminhos relativos dos links Markdown com destino de arquivo. Foram desconsiderados endereços externos, imagens, fragmentos da própria página e links com destino vazio. Na base anterior ao relatório:

- Há **15 ocorrências de links locais de arquivo** com destino existente: três saem do README, nove do índice, duas do guia de exclusão e uma da política de privacidade.
- Partindo do README e seguindo esses links, alcançam-se **11 dos 16 Markdown**, incluindo a própria página de partida. Os cinco restantes não são necessariamente documentos sem uso. A métrica só mede descoberta pela navegação interna.
- O [índice](../index.md) aponta para os termos. A política de privacidade e o procedimento de exclusão de conta foram incorporados depois, mas ficaram fora do índice. O procedimento aponta para os outros dois textos; a direção inversa não existe nessa navegação.
- As duas páginas de entrada usam a mesma imagem local, presente na árvore. Também envolvem três distintivos cada uma em links com destino vazio. Se forem apenas decorativos, retirar o link que envolve a imagem; se forem atalhos, definir destinos úteis.

**Prioridade editorial:** dar acesso direto, no índice, aos três documentos destinados aos usuários: termos, privacidade e exclusão de conta. Conferir a versão de cada um antes de promovê-lo. Separar “Como funciona”, “Regras e atendimento” e “Histórico de execução”. Não transformar o inventário de todos os arquivos em menu público automático. Uma página de referência histórica e uma orientação vigente exigem sinalizações diferentes.

Esse levantamento verifica nomes e caminhos no Git. Não houve navegação externa, publicação de site ou teste de renderização. O trecho condicional sobre publicação no final do índice não deve ser usado como prova de uma página em operação.

## 5. Estado de entrega e evidência técnica

O [guia 07](07-roadmap-execucao.md), linhas 31 a 42 e 85 a 97, distingue o fluxo visual do funcionamento integrado. A soma das sete linhas da tabela de telas fecha: **15 + 9 + 6 + 6 + 7 + 13 + 7 = 63**. O total coincide com a contagem declarada. A conferência é aritmética: os arquivos de tela mencionados não fazem parte deste acervo. A mesma quantidade em protótipos e em arquivos de interface não prova equivalência entre eles.

Os blocos do guia 07 registram 25 caixas em aberto: seis de integração, onze de testes e homologação e oito de operação. Trata-se da fotografia de 09/06. Não é possível inferir que as 25 continuem pendentes, tampouco que tenham sido resolvidas. Não existe aqui a trilha de versão e evidência para encerrar cada item.

Outra distinção importante: o critério de aceite do guia 07 admite simulação do pagamento em determinado contexto, enquanto a lista de integrações trata a operação real de forma separada. Para a retomada, usar três classificações:

| Classificação | Evidência mínima | O que ela não comprova |
|---|---|---|
| Especificado | Regra escrita, documento, revisão e data. | Tela implementada ou integração. |
| Demonstrado em simulação | Roteiro repetível, resultado e identificação da versão demonstrada. | Confirmação de uma operação real. |
| Validado de ponta a ponta | Versão, ambiente, cenário, resultado e registro revisado sem dados pessoais. | Que versões posteriores preservaram esse comportamento. |

Se a documentação passar a receber evidências, registrar apenas o necessário: identificador do requisito, revisão de referência, data, ambiente, resultado, limite da prova e próxima ação. A pasta de documentação não precisa conter dados de usuários para provar uma transição de estado.

## 6. Interface: decisões que o guia visual ainda deixa em aberto

O [guia visual](04-identidade-visual.md), linhas 18 a 45, propõe uma paleta, hierarquia tipográfica e componentes. Vale transformar a paleta em pares de uso. A escolha do par altera bastante a leitura mesmo sem mudar as cores da marca.

| Combinação calculada a partir do guia | Contraste aproximado | Uso sugerido para um protótipo |
|---|---:|---|
| Azul escuro sobre branco | 11,50:1 | Texto principal, títulos e resumo do pedido. |
| Azul médio sobre branco | 7,06:1 | Ações e informação secundária de leitura frequente. |
| Azul claro sobre branco | 3,34:1 | Evitar como texto pequeno se houver alternativa mais contrastante. |
| Celeste sobre branco | 1,74:1 | Usar como fundo ou detalhe, não como único sinal de estado. |
| Azul escuro sobre celeste | 6,60:1 | Alternativa para texto em destaque com fundo colorido. |

Cálculo local com as cores sólidas do documento: conversão dos canais sRGB para valores lineares, luminância relativa ponderada por 0,2126, 0,7152 e 0,0722, seguida da razão entre a maior e a menor luminância, somando 0,05 a cada uma. Não houve medição em tela ou certificação de acessibilidade.

Uma verificação visual útil seria colocar lado a lado três estados do mesmo pedido: **horário selecionado**, **aguardando confirmação** e **reserva confirmada**. O título e a próxima ação devem diferenciá-los mesmo sem cor. Conferir em largura pequena, com texto ampliado e sem depender de um ícone isolado para distinguir erro de espera.

## 7. Decisão de conservação

| Objeto | Recomendação | Condição para rever a decisão |
|---|---|---|
| Repositório remoto | Preservar a história. Manter editável enquanto houver orientação vigente a corrigir. | Arquivar se existir uma referência sucessora identificada ou se a documentação tiver passado a ser apenas histórica. Conferir antes os links usados fora do repositório. |
| Guias 01 a 06 | Conservar como recorte original do MVP. | Alinhar numeração e linguagem de reserva, datar a revisão e indicar quais regras continuam válidas. |
| Registro de execução | Preservar a fotografia de junho. | Acrescentar evidências novas com data e versão, em vez de apresentar a fotografia antiga como estado atual. |
| Clone local | Opcional. O ganho de espaço é marginal. | Manter se sustenta uma rotina editorial ou de sincronização. Se não houver dependência, considerar sua retirada somente após uma conferência atual. |

### Estado do clone de referência antes deste relatório

- **360 KiB** de espaço alocado, dos quais **208 KiB** correspondiam ao diretório Git. O restante era cerca de 152 KiB. A medida é do sistema de arquivos; não equivale ao tamanho de transferência nem garante espaço recuperável exato.
- Clone não raso, uma branch local e uma árvore de trabalho. A ponta local, a referência de acompanhamento e a ponta remota consultada concordavam em `58051e3`. Nenhum commit exclusivo de branch local, nenhum stash e nenhuma alteração preparada, pendente, não rastreada ou ignorada na consulta.
- A árvore da base não contém submódulos nem ponteiros Git LFS. Não apareceu um processo de montagem do aplicativo nesta árvore, mas isso não descarta consumidores externos.
- O novo Markdown altera a referência remota depois dessa fotografia. Uma cópia local que ainda esteja na base pode passar a aparecer atrás do remoto sem que tenha perdido trabalho local.

**Antes de retirar uma cópia:** repetir a conferência de branches, arquivos não versionados e ignorados, stashes e árvores de trabalho; confirmar que o remoto continua recuperável e que rotinas externas não apontam para o caminho local. Se surgir trabalho exclusivo ou dúvida sobre a custódia dos arquivos, preservar a cópia até resolver a divergência. Esta análise não removeu a cópia nem arquivou o projeto.

## 8. Ordem de retomada

1. **Definir a referência vigente.** Identificar qual versão descreve o produto atual, qual é apenas histórica e quais documentos devem continuar visíveis ao público. Revisar a adequação do material e do histórico para o público previsto antes de ampliar sua divulgação.
2. **Corrigir a navegação e os nomes de etapa.** A partir do índice, uma pessoa deve encontrar os textos de orientação sem conhecer os nomes dos arquivos. Duas pessoas que consultem a mesma etapa devem reconhecer a mesma ação.
3. **Conferir as regras no aplicativo em escopo próprio.** Começar pela separação entre seleção, pagamento pendente e reserva confirmada. Associar cada resultado a uma versão. Um roteiro de teste escrito aqui não substitui sua execução.
4. **Decidir o destino do acervo.** Se não houver manutenção ativa e a orientação vigente já estiver preservada em outro lugar, arquivar é uma opção melhor do que apagar o histórico. A decisão de manter o clone é independente.

**Limites da revisão:** análise estática do histórico, da estrutura, da navegação e dos guias de produto. Não houve execução do aplicativo, acesso a serviços, teste com usuários, leitura de registros pessoais para comprovação, auditoria jurídica ou validação de uma publicação externa. Os números descrevem a base indicada no início, sem contar o próprio relatório.
