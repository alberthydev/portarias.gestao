# Especificação de Regras de Negócio e Requisitos

**Projeto:** portarias.gestão - Sistema de Gestão de Portarias

**Autores:** Hygor Marques e Isadora Cozendey

## Regras de Negócio (RN) - Validações do Sistema

### Controle de Prazos e Vigências
* **RN01 - Mandato de Núcleos (CLA, CPPD, NEABI, NEGES, NGA):** O sistema não deve permitir datas de vigência que ultrapassem o limite máximo de 2 anos.
* **RN02 - Mandato da CIS Local:** O sistema deve bloquear prazos de vigência que excedam o limite máximo de 3 anos.
* **RN03 - Sazonalidade de Matrícula e Ingresso:** Portarias destinadas a comissões de ingresso, matrícula e validação PPI possuem data limite de vigência fixada obrigatoriamente em julho de 2026.
* **RN04 - Prazos de GTs e Bancas:** Grupos de trabalho e bancas avaliadoras devem possuir uma data de término obrigatória configurada para 30, 45 ou 60 dias para a entrega do relatório final.
* **RN05 - Vinculação de Fiscalização de Contrato:** A vigência da portaria de fiscalização de contrato fica estritamente limitada e atrelada ao período de validade do instrumento jurídico principal localizado no SIPAC.
* **RN06 - Justificativa de Efeito Retroativo:** É obrigatório o preenchimento do campo de justificativa textual para qualquer portaria que retroaja seus efeitos (ex: localização ou interrupção de férias).

### Restrições de Membros e Composição
* **RN07 - Impedimento de Acúmulo em Licitações (Segregação de Funções):** O sistema deve impedir que um mesmo número de SIAPE seja cadastrado simultaneamente como Agente de Contratação e Pregoeiro dentro do mesmo processo.
* **RN08 - Estrutura Mínima de Comissão:** O cadastro de qualquer comissão especial exige a definição obrigatória de ao menos um Presidente/Coordenador e um Presidente Suplente.
* **RN09 - Obrigatoriedade de Quota Discente:** Colegiados e núcleos específicos exigem a validação e preenchimento obrigatório de campos destinados a representantes discentes (alunos).

### Contabilidade de Carga Horária (Nota Técnica 001/2023)
* **RN10 - Limite para Colegiados:** O somatório de horas semanais do servidor em portarias de Colegiados não pode ultrapassar o teto de 0,5h (30 minutos).
* **RN11 - Limite para NDEs e CPPD:** O somatório de horas semanais do servidor nestas categorias não pode ultrapassar o teto de 1 hora.
* **RN12 - Limite para Núcleos e GTs:** O acúmulo de horas semanais deve ser travado entre 4h e 8h, dependendo da função exercida (membro ou coordenação).

### Integridade dos Dados e Modificações
* **RN13 - Bloqueio de Dados Inválidos na Origem:** Se o sistema identificar inconsistências em dados de servidores (Nome, setor, CH) antes do salvamento, o processo de criação da portaria deve ser sumariamente barrado.
* **RN14 - Imutabilidade da Portaria Original (Retificação):** Erros identificados após a publicação não alteram o documento original; o sistema deve gerar uma Retificação anexando um documento auxiliar e abrindo um histórico de modificações.
* **RN15 - Baixa Automática por Substituição:** Formulários que visam substituir servidores devem exigir o número da portaria anterior para revogá-la automaticamente no sistema, evitando duplicidade de vigência.
    

## 2. Requisitos Funcionais (RF)

### Gestão de Acessos e Perfis

-   **RF01 - Autenticação de Usuários:** Permitir o login de todos os usuários (servidores docentes, técnicos e alunos) baseando-se no sistema interno do IFC.
    
-   **RF02 - Controle de Permissões por Papel (RBAC):**
    
    -   **Diretor Geral (DG):** Nível máximo. Assina portarias e acessa relatórios sensíveis.
        
    -   **Emissor (Gabinete e CGP):** Permissão para cadastrar, editar, validar e tramitar as portarias.
        
    -   **Requerente (Servidores/Geral):** Pode solicitar portarias e consultar documentos associados ao seu perfil.
        

### Ciclo de Vida da Portaria (O Fluxo Principal)

-   **RF03 - Solicitação de Portaria:** O Requerente solicita a criação inserindo justificativa, objetivo, informações voláteis e processos associados.
    
-   **RF04 - Triagem e Emissão:** O Emissor (Gabinete ou CGP) revisa a solicitação, podendo **aprovar** ou **reprovar**.
    
-   **RF05 - Assinatura Eletrônica:** Uma vez aprovada, a portaria é enviada para a fila do Diretor Geral (DG) ou substituto legal para assinatura.
    
-   **RF06 - Integração de Publicação:** Após a assinatura do DG, o sistema deve disparar automaticamente o documento para publicação no **SIPAC**.
    

### Cadastro e Validações no Formulário

-   **RF07 - Preenchimento Automatizado de Dados:** Na criação de uma portaria, os dados do servidor (Nome, SIAPE, Setor, CH) devem ser puxados dinamicamente do sistema interno do IFC para evitar erros humanos.
    
-   **RF08 - Tratamento de Retificações e Revogações:**
    
    -   Se for uma **Retificação**, o sistema deve exigir um documento auxiliar e manter o histórico de alterações.
        
    -   Se for uma **Revogação/Substituição**, o formulário deve exigir obrigatoriamente o número da portaria anterior para dar baixa automática na antiga.
        
-   **RF09 - Gestão Dinâmica de Categorias:** Permitir que o Gabinete/CGP cadastre novas categorias de portaria caso a demanda não se enquadre nas padrões (Fiscalização, Lotação, Normalização, Pessoal, Comissões/GT, Retificação).
    

### Automação de Alertas

-   **RF10 - Alertas de Vencimento de Mandato:** Emitir alertas prioritários antes do vencimento de mandatos coletivos (2 e 3 anos) e comissões sazonais.
    
-   **RF11 - Alerta de Entrega de Relatórios:** Cobrar automaticamente o envio do relatório final para GTs e bancas (prazos de 30 a 60 dias).
    
-   **RF12 - Alerta de Irregularidade por Vencimento:** Caso uma portaria vença sem substituto, gerar alerta imediato de "irregularidade de representação" e "pendência de substituição".
    

### Relatórios e Visões

-   **RF13 - Relatório da Diretoria (Acesso Restrito ao DG):** Consolidação de dados sensíveis sobre servidores, contratos, carga horária acumulada e vigências gerais.
    
-   **RF14 - Relatório de Contexto do Servidor:** Permite ao servidor logado extrair um panorama geral de suas próprias portarias, detalhando sua carga horária empenhada, setores e categorias.
    
-   **RF15 - Relatório por Categorias:** Agrupamento e compilação de todas as portarias pertencentes a uma categoria específica.
    

## 3. Requisitos Não-Funcionais (RNF)

-   **RNF01 - Integrações de Sistemas (API/Middleware):** * O sistema **deve** se integrar ao **SIPAC** para armazenamento, protocolo e publicação de documentos oficiais.
    
    -   O sistema **deve** se integrar ao **Sistema Interno de Cadastro do IFC** para sincronização centralizada de servidores, discentes e estruturas organizacionais.
        
-   **RNF02 - Segurança e Privacidade de Dados:** O relatório da diretoria contém dados sensíveis e deve possuir controle estrito de criptografia e restrição de acesso em nível de banco de dados (apenas para o papel DG).
    
-   **RNF03 - Validação Antecipada (Sanidade dos Dados):** Todos os dados vindos de bases externas (Nome, setor, carga horária) precisam passar por uma camada de validação e consistência antes de persistidos em uma nova portaria.
    
-   **RNF04 - Padronização Visual (Boletins Oficiais):** A geração e exibição das portarias deve seguir rigorosamente o padrão visual público estabelecido nos boletins anuais da instituição.
    

### Estados da Portaria no Sistema

-   `Ativa` (Cadastrada/Em fluxo de assinatura)
    
-   `Vigente` (Assinada, publicada e dentro do prazo de validade)
    
-   `Retificada` (Alterada por documento auxiliar com histórico preservado)
    
-   `Revogada` (Substituída ou encerrada por ato posterior)