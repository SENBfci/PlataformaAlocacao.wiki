# Plataforma de Gerenciamento e Alocação de Funcionários no Centro de Triagem de Logística

## Faculdade de Computação e Informática  
**Curso:** Ciência da Computação  
**Disciplina:** Engenharia de Software  

### Equipe
- Gustavo Fugulin Soares da Silva - 10418552  
- Otto Martins Mota - 10418170  
- Yuri Milliet da Silva - 10417884  

**São Paulo, 01/2025**

---

## Sumário

1. [Contexto de Negócio e Processos](#contexto-de-negocio-e-processos)
   - [Modelo de Negócio](#modelo-de-negocio)
   - [Diagrama de Classes de Domínio](#diagrama-de-classes-de-dominio)
2. [Casos de Uso e Requisitos](#casos-de-uso-e-requisitos)
   - [Diagrama de Casos de Uso](#diagrama-de-casos-de-uso)
   - [Diagrama de Estados](#diagrama-de-estados)
   - [Protótipo](#prototipo)
   - [Requisitos Funcionais](#requisitos-funcionais)
   - [Requisitos Não Funcionais](#requisitos-nao-funcionais)
3. [Modelos de Projeto](#modelos-de-projeto)
4. [Modelos de Componentes](#modelos-de-componentes)
5. [Modelo de Implantação](#modelo-de-implantacao)

---

## 1. Objetivo
O objetivo deste projeto é desenvolver uma plataforma de gerenciamento e alocação de funcionários para um centro de triagem logística. O sistema permitirá a alocação eficiente de funcionários com base na demanda, disponibilidade e qualificação, otimizando os processos internos e aumentando a produtividade.

### 1.1 Necessidade de Negócio
Atualmente, a alocação de funcionários é realizada de forma manual ou por planilhas, causando ineficiências como:

- Superalocação ou subalocação de funcionários.
- Falta de visibilidade sobre disponibilidade e qualificação.
- Dificuldade na gestão de turnos e escalas.
- Impacto negativo na produtividade e no tempo de processamento de mercadorias.

O sistema proposto visa solucionar essas deficiências por meio de uma plataforma automatizada, capaz de distribuir a equipe de forma inteligente, dinâmica e automatizada, diminuindo todo o esforço do Gerente de Operações que só precisará confirmar a alocação, todo o trabalho de planilhas, organizar, comunicar os funcionários será executado pelo sistema.

### 1.2 Visão Atual do Negócio
Atualmente, a gestão da alocação de funcionários ocorre da seguinte forma:
1. O supervisor analisa manualmente a demanda do centro de triagem.
2. A distribuição dos funcionários é feita sem critérios otimizados.
3. Mudanças de turno ocorrem sem planejamento adequado.
4. O registro de horas trabalhadas é manual e propenso a erros.

![Diagrama BPMN As Is](https://github.com/user-attachments/assets/6dccbf3c-99db-4b76-9ef3-e49442076b43)

Imagem 1: Diagrama BPMN “As is”



---

## 2. Contexto de Negócio e Processos
A nova solução busca automatizar a distribuição dos recursos humanos com base na demanda operacional e disponibilidade dos funcionários. 

### Análise SWOT
| **Fator** | **Descrição** |
|---|---|
| **Forças** | Automação da alocação, melhor gerenciamento de escalas, redução de erros humanos. |
| **Fraquezas** | Necessidade de treinamento inicial, resistência à mudança por parte dos supervisores. |
| **Oportunidades** | Aumento da produtividade, melhor integração com outros sistemas logísticos, possibilidade de expansão. |
| **Ameaças** | Dependência de infraestrutura digital, possíveis falhas no algoritmo de alocação. |

### 2.1 Modelo de Negócio Proposto
Com a implantação da plataforma, o fluxo de trabalho será otimizado:
1. O sistema analisará automaticamente a demanda e funcionários disponíveis.
2. Um algoritmo sugerirá a alocação ideal.
3. Os supervisores poderão ajustar e confirmar as sugestões.
4. A escala de trabalho será gerenciada digitalmente.
5. Os funcionários receberão notificações automáticas sobre suas alocações.

![Diagrama BPMN TO BE](https://github.com/user-attachments/assets/26dc41e8-da66-4a41-9cef-0f71df775c7e)

Imagem 2: Diagrama BPMN “To be”


### 2.2 Diagrama de Classes de Domínio

![image](https://github.com/user-attachments/assets/ddeeb05e-ca01-4d2d-9911-22f336d09b24)

Imagem 3: Diagrama de Classe e Domínio

| Nome da Classe       | Descrição                                                                 |
|----------------------|---------------------------------------------------------------------------|
| ProcessoLogistico    | Representa o fluxo completo de atividades dentro do centro de triagem.    |
| Etapa                | Define uma etapa específica do processo logístico (ex: Separação, Conferência). |
| Papel                | Representa uma função a ser executada em uma Etapa (ex: Conferente, Embalador). |
| Supervisor           | Responsável por aprovar e ajustar as alocações de funcionários aos papéis. |
| Funcionario          | Representa um trabalhador, vinculado a um cargo e alocado a papéis conforme necessidade. |
| Cargo                | Representa o cargo do funcionário (ex: Operador, Conferente, Líder).       |
| Turno                | Período de trabalho com data, jornada e tipo (ex: Diurno, Noturno).       |
| Setor                | Unidade física ou funcional dentro do centro de triagem.                  |
| Alocacao             | Registra a designação de um funcionário para um papel, em uma etapa, setor e turno. |


# 3 Casos de Uso e Requisitos

### 3.1	Diagrama de Casos de Uso 

![image](https://github.com/user-attachments/assets/ce62305a-33b6-44a7-830c-fb6e2ddae296)

Imagem 4: Diagrama de Classe de Uso

### 3.2	Especificação do Cenário de Caso de Uso

#### UC01 - Verificar Disponibilidade

| **Item**            | **Descrição**                                                                 |
|---------------------|-------------------------------------------------------------------------------|
| **Atores**          | Supervisor, Funcionário                                                      |
| **Pré-condições**   | Usuário deve estar autenticado no sistema.                                   |
| **Fluxo Principal** | 1. O usuário acessa a função de verificação.  <br> 2. O sistema exibe a disponibilidade de funcionários. |
| **Fluxo Alternativo** | 1a. Em caso de erro, o sistema exibe mensagem de falha.                     |
| **Pós-condições**   | Usuário visualiza a disponibilidade atualizada.                              |

---

#### UC02 - Reajustar Alocação

| **Item**            | **Descrição**                                                                 |
|---------------------|-------------------------------------------------------------------------------|
| **Atores**          | Supervisor                                                                   |
| **Pré-condições**   | Usuário autenticado e acesso à alocação.                                     |
| **Fluxo Principal** | 1. O supervisor escolhe uma alocação.  <br> 2. Realiza os ajustes.  <br> 3. Confirma alteração. |
| **Fluxo Alternativo** | 2a. Caso a alocação não esteja disponível, é exibido aviso.                |
| **Pós-condições**   | Alocação alterada e atualizada no sistema.                                   |


## UC03 - Gerar Relatório

| **Item**            | **Descrição**                                                                 |
|---------------------|-------------------------------------------------------------------------------|
| **Atores**          | Supervisor                                                                   |
| **Pré-condições**   | Supervisor autenticado.                                                      |
| **Fluxo Principal** | 1. O supervisor solicita relatório.  <br> 2. O sistema gera e exibe o documento. |
| **Fluxo Alternativo** | 1a. Caso não haja dados suficientes, sistema notifica.                     |
| **Pós-condições**   | Relatório gerado e disponível para visualização ou download.                 |

---

## UC04 - Aprovar Alocação

| **Item**            | **Descrição**                                                                 |
|---------------------|-------------------------------------------------------------------------------|
| **Atores**          | Supervisor                                                                   |
| **Pré-condições**   | Alocação deve estar em estado pendente.                                      |
| **Fluxo Principal** | 1. Supervisor visualiza lista de alocações pendentes.  <br> 2. Aprova uma alocação. |
| **Fluxo Alternativo** | 1a. Nenhuma alocação pendente encontrada.                                  |
| **Pós-condições**   | Alocação aprovada e registrada.                                              |


## UC05 - Processar Alocação

| **Item**            | **Descrição**                                                                 |
|---------------------|-------------------------------------------------------------------------------|
| **Atores**          | Sistema                                                                      |
| **Pré-condições**   | Alocação aprovada pelo supervisor.                                           |
| **Fluxo Principal** | 1. Sistema processa a alocação.  <br> 2. Atualiza os registros.              |
| **Fluxo Alternativo** | 1a. Em caso de erro de sistema, operação é registrada como falha.          |
| **Pós-condições**   | Alocação processada automaticamente.                                         |

---

## UC06 - Enviar Notificação

| **Item**            | **Descrição**                                                                 |
|---------------------|-------------------------------------------------------------------------------|
| **Atores**          | Sistema                                                                      |
| **Pré-condições**   | Alocação processada.                                                         |
| **Fluxo Principal** | 1. Sistema identifica usuário afetado.  <br> 2. Envia notificação sobre a alocação. |
| **Fluxo Alternativo** | 1a. Falha no envio gera registro de erro.                                  |
| **Pós-condições**   | Usuário é notificado.                                                        |

---

## UC07 - Receber Notificação

| **Item**            | **Descrição**                                                                 |
|---------------------|-------------------------------------------------------------------------------|
| **Atores**          | Funcionário                                                                  |
| **Pré-condições**   | Notificação enviada pelo sistema.                                            |
| **Fluxo Principal** | 1. Funcionário acessa o sistema.  <br> 2. Visualiza notificação recebida.     |
| **Fluxo Alternativo** | 1a. Funcionário não acessa a notificação.                                  |
| **Pós-condições**   | Notificação lida e interpretada pelo funcionário.                            |

## UC08 - Enviar Relatório de Vendas

| **Item**            | **Descrição**                                                                 |
|---------------------|-------------------------------------------------------------------------------|
| **Atores**          | Equipe de Vendas, Supervisor, Sistema                                                          |
| **Pré-condições**   | Supervisor autenticado e relatório gerado                                    |
| **Fluxo Principal** | 1. O supervisor solicita o envio do relatório de vendas.  <br> 2. A Equipe de vendas envia o relatório para o Supervisor. <br> 3. Supervisor faz upload do relatório no Sistema. |
| **Fluxo Alternativo** | 2a. Em caso de falha no envio, o sistema exibe uma mensagem de erro.        |
| **Pós-condições**   | Relatório enviado com sucesso à Equipe de Vendas.                            |

### 3.3	Diagrama de Estados

![Diagrama de Estados](https://github.com/user-attachments/assets/21496e51-2823-4b4c-ab68-0143bc123ad6)

Imagem 5: Diagrama de Estados

### 3.4	Protótipo

#### Dashboard Principal
![image](https://github.com/user-attachments/assets/b8a7e600-4196-4a4f-baf6-69c5e9eab8b9)

#### Aba de Gestão de Alocações
![image](https://github.com/user-attachments/assets/4b8fabf1-c5df-4b9a-bd20-c99349a24eeb)

#### Aba referente ao Relatório de vendas que foi feito o Uploado par o sistema
![image](https://github.com/user-attachments/assets/cb5011e1-ca1c-4d5c-aad5-00c01ef9202a)

#### Aba de Notificações
![image](https://github.com/user-attachments/assets/d9175ffa-88c1-4126-96a1-c5b53b76e577)


### 3.5	Requisitos Funcionais

| ID RF | Descrição                                                                 |
|-------|---------------------------------------------------------------------------|
| RF01  | O sistema deve permitir o cadastro de funcionários e supervisores        |
| RF02  | O sistema deve permitir o supervisor solicitar alocação                  |
| RF03  | O sistema deve verificar disponibilidade e qualificação automaticamente  |
| RF04  | O sistema deve permitir ao supervisor aprovar ou reajustar alocações     |
| RF05  | O sistema deve notificar automaticamente o funcionário sobre a alocação  |
| RF06  | O sistema deve permitir visualização de escalas e relatórios             |
| RF07  | O sistema deve calcular a demanda de funcionários por setor              |
| RF08  | O funcionário pode atualizar suas qualificações                           |
| RF09  | O sistema deve registrar o status de cada alocação                       |
| RF10  | O sistema deve gerar relatórios de produtividade e utilização            |

### 3.6	Requisitos Não Funcionais

| ID RF  | Descrição                                                                 | Classificação    |
|--------|---------------------------------------------------------------------------|------------------|
| RNF01  | O sistema deve estar disponível 99.9% do tempo                            | Disponibilidade  |
| RNF02  | O sistema deve ser responsivo e acessível via navegador web              | Usabilidade      |
| RNF03  | Os dados devem ser salvos em banco relacional (ex: PostgreSQL)           | Armazenamento    |
| RNF04  | A autenticação deve ser segura (com senha criptografada)                 | Segurança        |
| RNF05  | A interface deve ser amigável e intuitiva                                 | Usabilidade      |
| RNF06  | As operações críticas devem responder em até 2 segundos                  | Desempenho       |
| RNF07  | Deve haver logs de todas as ações dos usuários                           | Rastreabilidade  |
| RNF08  | O sistema deve ser compatível com navegadores modernos                   | Compatibilidade  |