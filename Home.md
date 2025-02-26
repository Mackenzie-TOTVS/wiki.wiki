## Bernardo Francisco de oliveira Silva RA : 10435832

# 📌AgendeJá - - Sistema de Agendamento de Consultas Médicas

> 🌟 Um pequeno resumo sobre o projeto.

O **agendeJá** é um sistema de agendamento de consultas médicas que permite que **pacientes marquem e gerenciem seus atendimentos** de forma rápida e eficiente, sem precisar ligar para a clínica.  

A plataforma possibilita que **médicos e recepcionistas organizem a agenda** de maneira digital, reduzindo erros e otimizando o atendimento.  

 **Marcação de consultas online** – Pacientes escolhem especialidade, data e horário disponíveis.  
 **Gestão de agenda para médicos** – Médicos visualizam e administram seus horários.  
 **Notificações automáticas** – Lembretes por e-mail ou SMS para evitar faltas.  
 **Interface intuitiva** – Fácil de usar para todos os usuários.  
 **Segurança de dados** – Proteção das informações dos pacientes conforme a LGPD. 

---

## 📖 Sumario 
- [1️⃣ Introdução](#1️⃣-introdução)  
- [2️⃣ Cenário de Negócio](#2️⃣-cenário-de-negócio)  
  - [2.1 Problema ou Oportunidade Percebida](#21-problema-ou-oportunidade-percebida)  
  - [2.2 Justificativa para a Demanda](#22-justificativa-para-a-demanda)  
  - [2.3 Descrição do Produto](#23-descrição-do-produto)  
  - [2.4 Clientes, Usuários e Envolvidos](#24-clientes-usuários-e-envolvidos)  
  - [2.5 Critérios de Qualidade](#25-critérios-de-qualidade)  
- [3️⃣ Modelo de Casos de Uso](#3️⃣-modelo-de-casos-de-uso)  
  - [3.1 Identificação dos Casos de Uso](#31-identificação-dos-casos-de-uso)  
  - [3.2 Descrição Resumida dos Casos de Uso](#32-descrição-resumida-dos-casos-de-uso)  
  - [3.3 Caso de Uso Crítico - Descrição Detalhada](#33-caso-de-uso-crítico---descrição-detalhada)  
- [4️⃣ Diagrama UML do Caso de Uso](#4️⃣-diagrama-uml-do-caso-de-uso)  
- [5️⃣ Conclusão](#5️⃣-conclusão)

-- 


# 📌 2. Cenário de Negócio  

## 🔹 2.1 Problema ou Oportunidade Percebida  
O atual processo de marcação de consultas médicas apresenta desafios, tais como:  
- Longas esperas em chamadas telefônicas.  
- Possibilidade de erros no agendamento manual.  
- Falta de lembretes para pacientes, resultando em ausências.  
- Dificuldade para médicos organizarem suas agendas.  

O **AgendeJá** propõe uma solução digital para eliminar esses problemas e tornar o processo mais eficiente.  

---

## 🔹 2.2 Justificativa para a Demanda  
**Por que esse sistema é necessário?**  
- Pacientes querem marcar consultas de forma simples e rápida.  
- Clínicas precisam de organização na gestão da agenda.  
- Médicos necessitam de uma plataforma confiável para administrar atendimentos.  
- A tecnologia pode reduzir falhas, otimizando a experiência para todos os envolvidos.  

---

## 🔹 2.3 Descrição do Produto  
O **AgendeJá** é uma **plataforma digital** que permite que pacientes, médicos e clínicas organizem os atendimentos de forma eficiente.  

🔹 **Principais funcionalidades:**  
 **Marcação de consultas online** – Pacientes escolhem especialidade, data e horário disponíveis.  
 **Gestão de agenda para médicos** – Médicos visualizam e administram seus horários.  
 **Notificações automáticas** – Lembretes por e-mail ou SMS para evitar faltas.  
 **Interface intuitiva** – Fácil de usar para todos os usuários.  
 **Segurança de dados** – Proteção das informações dos pacientes conforme a LGPD.  

---

## 🔹 2.4 Clientes, Usuários e Envolvidos  
👥 **Usuários principais:**  
- **Pacientes:** Marcam e acompanham consultas.  
- **Médicos:** Organizam e confirmam atendimentos.  
- **Recepcionistas:** Administram os agendamentos.  

👤 **Outros envolvidos:**  
- **Clínicas/Hospitais** – Administradores do sistema.  
- **Desenvolvedores** – Responsáveis pela manutenção do software.  

---

## 🔹 2.5 Critérios de Qualidade  
🔹 **Requisitos essenciais do sistema:**  
 **Interface intuitiva:** Deve ser fácil de usar para pacientes e médicos.  
 **Segurança e conformidade com a LGPD:** Proteção dos dados dos usuários.  
 **Disponibilidade:** O sistema deve estar acessível 24/7.  
 **Lembretes automáticos:** Notificações para reduzir ausências.  
 **Escalabilidade:** Capacidade de crescer conforme a demanda da clínica.  

---


# 📌 Especificação de Caso de Uso - AgendeJá 

## 📊 1. Identificação dos Casos de Uso  

A tabela abaixo apresenta os principais atores do **AgendeJá**.

| **Código** | **Nome dos Atores** |
|------------|------------------------|
| CU01 | Paciente
| CU02 | Médico 
| CU03 | Recepcionista
| CU04 | Sistema  

---

## 📌 1.1 Descrição Resumida dos Casos de Uso  

A tabela abaixo apresenta um resumo dos principais casos de uso do **MediAgenda**.

| **Código** | **Nome do Caso de Uso** | **Atores** | **Descrição Resumida** |
|------------|------------------------|------------|-------------------------|
| CU01 | Paciente marca consulta | Paciente, Sistema | O paciente acessa o sistema, escolhe a especialidade, seleciona um médico e agenda a consulta. O sistema confirma o agendamento e envia uma notificação. |
| CU02 | Médico visualiza agenda | Médico, Sistema | O médico acessa o sistema para visualizar e gerenciar sua agenda de atendimentos, podendo confirmar, reagendar ou cancelar consultas. |
| CU03 | Recepcionista gerencia consultas | Recepcionista, Paciente, Sistema | A recepcionista acessa o sistema para alterar, cancelar ou confirmar consultas, garantindo que os horários fiquem organizados. O paciente recebe notificações sobre as mudanças. |
| CU04 | Sistema envia lembretes | Sistema, Paciente | O sistema automaticamente envia notificações por e-mail ou SMS para lembrar os pacientes sobre consultas agendadas e evitar faltas. |



## 🎯 2. Caso de Uso Crítico - Descrição Detalhada  

Aqui está a especificação detalhada do caso de uso **"Paciente marca consulta"**, um dos processos mais importantes do **MediAgenda**.

---

### 📌 Especificação de Caso de Uso  

| **Campo** | **Descrição** |
|------------|--------------|
| **Identificador** | CU01 |
| **Nome** | Paciente marca consulta |
| **Atores** | Paciente, Sistema |
| **Sumário** | O paciente acessa o sistema, escolhe a especialidade, seleciona um médico e agenda uma consulta. O sistema confirma o agendamento e envia uma notificação ao paciente. |
| **Pré-condição** | O paciente deve estar cadastrado e logado no sistema. |
| **Pós-condição** | A consulta é registrada, e o paciente recebe uma notificação por e-mail ou SMS com a confirmação da consulta. |

---

### 📌 Fluxo Principal  

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 1. O paciente acessa o sistema e faz login. | 2. Valida as credenciais e exibe o painel principal. |
| 3. O paciente seleciona a opção "Marcar Consulta". | 4. Exibe a lista de especialidades disponíveis. |
| 5. O paciente escolhe a especialidade desejada. | 6. Exibe os médicos disponíveis para a especialidade escolhida. |
| 7. O paciente seleciona um médico. | 8. Exibe os horários disponíveis do médico. |
| 9. O paciente escolhe um horário. | 10. Registra o agendamento e gera uma confirmação. |
| 11. O paciente confirma a consulta. | 12. Envia uma notificação de confirmação ao paciente. |

---

### 📌 Fluxos Alternativos  

#### **5a. Paciente deseja visualizar detalhes do médico antes de escolher**
| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 1. O paciente seleciona "Ver Perfil do Médico". | 2. Exibe informações detalhadas sobre o médico (experiência, avaliações, etc.). |
| 3. O paciente decide prosseguir com o agendamento. | 4. Retorna à tela de seleção de horários. |

---

### 📌 Fluxos de Exceção  

#### **4a. Paciente não está logado no sistema**
| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 1. O paciente tenta acessar a opção "Marcar Consulta". | 2. O sistema redireciona para a tela de login. |

#### **10a. Médico não tem horários disponíveis**
| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 1. O paciente seleciona um médico sem horários disponíveis. | 2. O sistema informa que não há horários e sugere outros médicos. |

---







## 🚀 Diagrama UML 


<img width="599" alt="Captura de Tela 2025-02-23 às 12 49 44" src="https://github.com/user-attachments/assets/87a98331-f561-4531-ac77-4236c1d95cc3" />

