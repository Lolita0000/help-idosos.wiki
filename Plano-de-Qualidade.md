**Baseado na ISO/IEC 25010:2011, não na 2023**

---

## 1. Atributos de qualidade

### 1.1 Adequação funcional

**Justificativa:** o sistema precisa cumprir corretamente o registro de observações, controle de acesso por perfil, geração de PDF e rastreabilidade de ações. Desvios funcionais comprometem a confiança do usuário que depende do app para seus registros médicos e relacionados. 

| Meta | Critério |
|---|---|
| Completude funcional | 100% das histórias de usuário definidas implementadas e verificáveis |
| Correção funcional | 95% dos casos de teste executados sem comportamento divergente das regras de negócio documentadas |
| Adequação funcional | 100% das funcionalidades implementadas rastreáveis a um requisito definido no escopo |

---

### 1.2 Segurança

**Justificativa:** o sistema armazena dados sensíveis dos usuários, exigindo controle de acesso rigoroso, rastreabilidade de ações e conformidade com a LGPD. Falhas de segurança nesse contexto têm impacto direto na privacidade dos usuários.

| Meta | Critério |
|---|---|
| Confidencialidade | dados de um workspace inacessíveis a usuários externos a ele |
| Não repúdio | toda ação sensível registrada em `AuditLog` com usuário e timestamp |
| Autenticidade | autenticação obrigatória para qualquer acesso a dados |
| Responsabilização | capacidade de identificar o autor de qualquer ação sensível a partir dos logs |

---

### 1.3 Manutenibilidade

**Justificativa:** o projeto tem *capacidade* de expansão com integrações com o SUS, controle de medicamentos, tags customizadas e afins. Entretanto nenhuma dessas funcionalidades está planejada para o MVP.

***Nota:** ocorreram diversos debates sobre a relevância da integração com o SUS, entretanto a licença do projeto (GPLv3) garante que o código seja para sempre open source, incluindo seus trabalhos derivativos. Para integrações sensíveis como essa que lidam com dados extremamente sensíveis de pessoas físicas, foi feita a decisão de **não** implementar essa feature.*

| Meta | Critério |
|---|---|
| Modularidade | separação clara entre camadas (controller, service, repository) |
| Analisabilidade | documentação de arquitetura cobrindo todas as decisões técnicas relevantes |
| Modificabilidade | adição de novo label de entry sem alteração em mais de um arquivo |
| Testabilidade | cobertura mínima de 85% nos serviços de backend com testes unitários |

---

### 1.4 Usabilidade

**Justificativa:** o público alvo inclui idosos e pessoas com baixa familiaridade com tecnologia. A interface precisa ser acessível e autoexplicativa, mitigando a necessidade de suporte externo.

| Meta | Critério |
|---|---|
| Reconhecimento de adequação | usuário novo consegue registrar uma entry em até 3 minutos sem instrução prévia |
| Aprendizibilidade | fluxos principais concluídos sem erro na segunda tentativa |
| Proteção contra erro | sistema impede submissão de formulários com campos obrigatórios vazios |

---

### 1.5 Confiabilidade

**Justificativa:** registros de saúde não podem ser perdidos por falhas no sistema. A disponibilidade e integridade dos dados são requisitos básicos para a confiança dos usuários.

| Meta | Critério |
|---|---|
| Maturidade | ausência de falhas críticas em fluxos principais durante validação |
| Disponibilidade | sistema operacional durante 98% do tempo em ambiente de produção |
| Recuperabilidade | em caso de falha, nenhum dado confirmado pelo backend é perdido |

---

### 1.6 Eficiência de desempenho

**Justificativa:** o sistema será acessado por usuários com dispositivos e conexões variados, incluindo sistemas operacionais e navegadores obsoletos. Respostas lentas geram abandono e desconfiança.

| Meta | Critério |
|---|---|
| Comportamento temporal | 95% das requisições dos endpoints principais devem retornar resposta HTTP em até 500ms, considerando o intervalo entre o envio da requisição pelo cliente e o recebimento da resposta do backend em ambiente local controlado |
| Utilização de recursos | ausência de memory leaks identificáveis em sessão de uso contínuo de 30 minutos |

---

## 2. Metodologia de validação

### 2.1 Adequação funcional

**Métricas:** percentual de histórias de usuário implementadas; ausência de comportamento divergente das regras documentadas.

**Procedimento:** execução de testes manuais baseados nas histórias de usuário definidas, verificando se cada critério de aceitação é satisfeito. O registro dos resultados será através de um checklist vinculado à documentação.

**Forma de medição:** cada fluxo principal do sistema será executado múltiplas vezes em ambiente controlado. Será contabilizada a quantidade de histórias de usuário implementadas corretamente, o número de testes aprovados e a quantidade de funcionalidades associadas aos requisitos definidos no escopo do projeto. Os resultados serão avaliados em percentual sobre o total de funcionalidades planejadas.

**Critério de aprovação:**

- 100% das histórias de usuário previstas implementadas e verificáveis;
- pelo menos 95% dos casos de teste executados sem divergência em relação às regras de negócio documentadas;
- 100% das funcionalidades implementadas rastreáveis aos requisitos definidos no escopo.

---

###  2.2 Segurança

**Metricas:** cobertura dos fluxos de autenticação e autorização por testes; presença de registros em `AuditLog` para ações sensíveis.

**Procedimento:** testes manuais de acesso indevido (como por exemplo um membro tentando acessar um workspace do qual não faz parte); verificação de registros de auditoria após operações sensíveis; revisão de código focada em endpoints sem autenticação.

**Método recomendável mas inviável no contexto do projeto:** realização de *penetration testing* por um profissional especializado.

**Forma de medição:** cada fluxo sensível será executado ao menos 5 vezes em ambiente controlado. Será contabilizada a quantidade de acessos indevidos corretamente bloqueados e a quantidade de ações registradas em auditoria. O resultado será calculado em percentual sobre o total de testes executados.

**Critério de aprovação:**

- 100% das tentativas de acesso indevido devem retornar erro de autorização ou autenticação;
- 100% das ações sensíveis devem possuir registro correspondente no AuditLog;
- nenhum endpoint protegido deve permitir acesso sem autenticação válida.

---

### 2.3 Manutenibilidade

**Métricas:** cobertura de testes unitários nos serviços de backend; aderência
à separação de camadas identificável por revisão de código.

**Ferramentas:** xUnit para testes unitários no ASP.NET; revisão de código via
pull requests com ao menos um aprovador antes do merge.

**Método recomendável mas inviável no contexto do projeto:** análise estática
automatizada de métricas de código (complexidade ciclomática, acoplamento,
coesão) com ferramentas como SonarQube integradas ao pipeline de CI/CD.

**Forma de medição:** a cobertura será medida através dos relatórios gerados pela ferramenta de testes unitários, calculando o percentual de métodos e serviços executados durante os testes. A aderência arquitetural será validada por revisão manual do código-fonte, contabilizando possíveis violações da separação de responsabilidades entre camadas.

**Critério de aprovação:**

- cobertura mínima de 85% dos serviços de backend por testes unitários;
- ausência de violações críticas da arquitetura em camadas;
- alterações simples, como adição de novos labels de entry, realizadas sem necessidade de modificação extensa em múltiplos arquivos.

---

### 2.4 Usabilidade

**Métricas:** tempo para completar fluxos principais; taxa de erro em primeira
tentativa.

**Procedimento:** sessões de teste com usuários reais, observando a execução
dos fluxos de criação de workspace, ingresso via código e registro de entry.
Coleta informal de feedback.

**Método recomendável mas inviável no contexto do projeto:** testes de usabilidade
formais com protocolo *think aloud* aplicados com amostra representativa do
público alvo, incluindo idosos, com análise quantitativa de métricas de
eficiência e satisfação via escala SUS (*System Usability Scale*).

**Forma de medição:** cada participante executará os fluxos principais individualmente em ambiente controlado. O tempo será medido manualmente com cronômetro desde o início até a conclusão da tarefa. Será contabilizada a quantidade de erros cometidos e a necessidade de auxílio externo durante a execução.

**Critério de aprovação:**

- usuários novos devem conseguir registrar uma entry em até 3 minutos;
- pelo menos 90% dos participantes devem concluir os fluxos principais sem auxílio externo na segunda tentativa;
- 100% dos formulários críticos devem impedir envio com campos obrigatórios vazios.

---

### 2.5 Confiabilidade

**Métricas:** número de falhas críticas identificadas em validação; comportamento
do sistema após reinicialização dos containers.

**Procedimento:** execução dos fluxos principais repetidamente em ambiente
Dockerizado, verificando a consistência dos dados após reinicialização. Validação
de que soft deletes e registros de auditoria persistem corretamente.

**Método recomendável mas inviável no contexto do projeto:** testes de carga e
*chaos engineering* simulando falhas de infra (queda de container,
indisponibilidade do banco) para validar comportamento de recuperação.

**Forma de medição:** os fluxos principais serão executados múltiplas vezes em ambiente controlado. Após cada reinicialização dos containers, será verificado se os dados previamente persistidos permanecem íntegros no banco de dados, incluindo registros de auditoria e soft deletes. Também será contabilizada a ocorrência de falhas críticas que impeçam a continuidade normal do sistema.

**Critério de aprovação:**

- ausência de falhas críticas nos fluxos principais durante os testes de validação;
- 100% dos dados confirmados pelo backend preservados após reinicialização dos containers;
- registros de auditoria e soft deletes persistindo corretamente após reinicialização do ambiente.

---

### 2.6 Eficiência de Desempenho

**Métricas:** tempo de resposta dos endpoints principais medido em ambiente local controlado, considerando o intervalo entre o envio da requisição pelo cliente e o recebimento da resposta HTTP do backend.

**Ferramentas:** aba Network do DevTools do navegador para medição de tempo de resposta; Swagger para testes diretos nos endpoints da API.

**Forma de medição:** cada endpoint principal será executado ao menos 10 vezes consecutivas em condições normais de uso. A primeira execução poderá ser desconsiderada devido ao carregamento inicial da aplicação. Será utilizada a média aritmética dos tempos restantes para avaliação do desempenho. O consumo de memória será monitorado durante sessão contínua de aproximadamente 30 minutos.

**Procedimento:** os testes serão realizados em ambiente local Dockerizado utilizando localhost, reduzindo interferências de internet externa e variações de rede. Durante os testes serão observados os tempos de resposta das requisições e o comportamento do consumo de memória da aplicação.

**Critério de aprovação:**

- pelo menos 95% das requisições dos endpoints principais devem responder em até 500ms em ambiente local controlado;
- ausência de crescimento contínuo de memória caracterizando possíveis memory leaks durante o período de teste;
- estabilidade dos tempos de resposta sem variações críticas durante execuções consecutivas.

**Método recomendável mas inviável no contexto do projeto:** testes de carga simulando múltiplos usuários simultâneos com ferramentas como k6 ou JMeter, estabelecendo baseline de desempenho e verificando gargalos antes da implantação.