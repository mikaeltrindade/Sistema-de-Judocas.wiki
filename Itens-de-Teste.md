**6. Itens de Teste**

**6.1. E1 - Adicionar Aluno**

* Verificar o fluxo principal de cadastro de aluno.
* Testar o fluxo alternativo para dados inválidos e obrigatórios ausentes.
* Confirmar a geração do número de filiado e a emissão da carteira de filiação.

**6.2 E2 - Buscar Aluno**

* Testar busca por número de registro e nome do aluno.
* Confirmar o retorno de múltiplos resultados quando dados incompletos são fornecidos.
* Validar mensagens de erro quando nenhum resultado é encontrado.

**6.3 E3 - Atualizar Aluno**

* Validar a atualização de dados existentes.
* Confirmar que o sistema exibe corretamente os dados antes de atualizá-los.
* Testar fluxos alternativos de busca para localizar o aluno.

**6.4 E4 - Adicionar Professor**

* Verificar o cadastro de professores novos e de filiados existentes (alunos).
* Validar a associação de entidades a professores.
* Confirmar a emissão de carteiras de filiação.

**6.5 E5 - Buscar Professor**

* Testar busca por número de registro e nome.
* Validar o retorno de resultados ou mensagens de erro para casos sem correspondência.

**6.6 E6 - Atualizar Professor**

* Confirmar a edição de dados de professores cadastrados.
* Testar a busca prévia de dados antes da atualização.

**6.7 E7 - Adicionar Entidade**

* Testar o registro de novas entidades e a validação de dados obrigatórios.
* Confirmar a associação de entidades a professores.

**6.8 E8 - Buscar Entidade**

* Validar o fluxo de busca por nome.
* Testar o comportamento para consultas sem resultados.

**6.9 E9 - Atualizar Entidade**

* Confirmar o processo de atualização de dados de entidades.
* Testar a busca de entidades antes de realizar a atualização.

**6.10 E10 - Emitir Relatórios**

* Validar a geração de relatórios de alunos, professores e entidades.
* Confirmar o formato de saída (PDF ou similar).

**6.11 E11 - Emitir Carteira de Filiado**

* Testar a emissão de carteiras durante o cadastro.
* Validar a emissão de segunda via mediante justificativa (ex.: roubo, perda).

**6.12 E12 - Lista de Aniversariantes do Mês**

* Validar a emissão da lista de aniversariantes com base no mês atual ou em um mês específico.
