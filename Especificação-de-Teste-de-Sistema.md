## **1. Identificação do Teste**

* ID do Teste: TS-FPJ-001
* Título: Teste Completo do Sistema para a Federação Piauiense de Judô (FPIJ)
* Versão: 1.0
* Autores: Lucas Martiniano Rocha e Mikael Batista da Trindade

## **2. Objetivo do Teste**

Verificar a funcionalidade, desempenho e conformidade do sistema **JitaKyoei** em relação aos requisitos funcionais e não funcionais, assegurando que:

* O sistema realiza corretamente os cadastros, buscas, atualizações e exclusões de dados (alunos, professores e entidades).
* O fluxo de emissão de carteiras e relatórios ocorre sem erros.
* A usabilidade, integridade e desempenho atendem às expectativas descritas na documentação.

## **3. Escopo do Teste**

**Funcionalidades abrangidas:**

* Cadastro, busca, atualização e remoção de alunos, professores e entidades.
* Emissão de carteiras de filiação.
* Emissão de relatórios (ex.: aniversariantes do mês, filiados cadastrados).
* Interface gráfica e comportamento responsivo.

**Não serão testadas:**

* Atualizações futuras ou integrações externas não descritas na documentação.

## **4. Critérios de Aceitação**

O teste será considerado bem-sucedido se:

1. Todos os casos de uso funcionais (E1 a E12) forem executados sem erros críticos.
2. O sistema respeitar fluxos alternativos e trate adequadamente entradas inválidas.
3. A interface atenda aos requisitos de usabilidade e confiabilidade.


## **5. Pré-condições**

1. O ambiente de teste está configurado com o sistema operacional Windows e o sistema "JitaKyoei" instalado.
2. O banco de dados inicial foi populado com dados fictícios para simulação.
3. As credenciais do secretário estão configuradas para autenticação no sistema.

## **6. Itens de Teste**

6.1. **E1 - Adicionar Aluno**

* Verificar o fluxo principal de cadastro de aluno.
* Testar o fluxo alternativo para dados inválidos e obrigatórios ausentes.
* Confirmar a geração do número de filiado e a emissão da carteira de filiação.

6.2 **E2 - Buscar Aluno**

* Testar busca por número de registro e nome do aluno.
* Confirmar o retorno de múltiplos resultados quando dados incompletos são fornecidos.
* Validar mensagens de erro quando nenhum resultado é encontrado.

6.3 **E3 - Atualizar Aluno**

* Validar a atualização de dados existentes.
* Confirmar que o sistema exibe corretamente os dados antes de atualizá-los.
* Testar fluxos alternativos de busca para localizar o aluno.

6.4 **E4 - Adicionar Professor**

* Verificar o cadastro de professores novos e de filiados existentes (alunos).
* Validar a associação de entidades a professores.
* Confirmar a emissão de carteiras de filiação.

6.5 **E5 - Buscar Professor**

* Testar busca por número de registro e nome.
* Validar o retorno de resultados ou mensagens de erro para casos sem correspondência.

6.6 **E6 - Atualizar Professor**

* Confirmar a edição de dados de professores cadastrados.
* Testar a busca prévia de dados antes da atualização.

6.7 **E7 - Adicionar Entidade**

* Testar o registro de novas entidades e a validação de dados obrigatórios.
* Confirmar a associação de entidades a professores.

6.8 **E8 - Buscar Entidade**

* Validar o fluxo de busca por nome.
* Testar o comportamento para consultas sem resultados.

6.9 **E9 - Atualizar Entidade**

* Confirmar o processo de atualização de dados de entidades.
* Testar a busca de entidades antes de realizar a atualização.

6.10 **E10 - Emitir Relatórios**

* Validar a geração de relatórios de alunos, professores e entidades.
* Confirmar o formato de saída (PDF ou similar).

6.11 **E11 - Emitir Carteira de Filiado**

* Testar a emissão de carteiras durante o cadastro.
* Validar a emissão de segunda via mediante justificativa (ex.: roubo, perda).

6.12 **E12 - Lista de Aniversariantes do Mês**

* Validar a emissão da lista de aniversariantes com base no mês atual ou em um mês específico.

## **7. Fluxo do Teste**

Cada item de teste será executado com os seguintes passos:

1. Configuração inicial do sistema.
2. Execução do fluxo principal (passos normais).
3. Teste dos fluxos alternativos (dados inválidos, obrigatórios ausentes, etc.).
4. Validação dos resultados esperados.
5. Registro de resultados obtidos (sucesso/falha).

## **8. Ambiente de Teste**

* Hardware: PC com 8GB de RAM, processador i5.
* Software: Sistema operacional Windows 10, banco de dados embarcado configurado.
* Rede: Local, sem dependências externas.
* Ferramentas: Ferramenta de captura de logs e software para comparação de dados esperados/obtidos.

## **9. Riscos e Dependências**

* Risco de dados fictícios incompletos impactarem nos testes.
* Dependência do treinamento prévio do secretário para execução.

## **10. Critérios de Saída**

* Todos os itens de teste foram executados.
* Todas as falhas foram documentadas e discutidas com a equipe.