# 🚀 Treinando uma IA de Aprendizagem com NotebookLM: SAP Ariba SLP & Master Data Governance

## 📖 Sobre o Projeto

Este projeto foi desenvolvido como parte do desafio **"Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM"** da DIO.

O objetivo foi utilizar o **Google NotebookLM** como ferramenta de aprendizagem ativa para estudar conceitos avançados relacionados ao **SAP Ariba Supplier Lifecycle and Performance (SLP)**, governança de dados mestres, integração com ERP e sincronização de fornecedores através do **SAP Ariba Cloud Integration Gateway (CIG)**.

Durante o estudo, foram utilizadas fontes técnicas oficiais, vídeos especializados e técnicas de engenharia de prompts para construir conhecimento estruturado, validar informações e consolidar um material de consulta reutilizável.

---

# 🎯 Contexto e Objetivos

## Tema Escolhido

**SAP Ariba Supplier Lifecycle and Performance (SLP)** e **Governança de Dados Mestres**.

## Objetivos de Aprendizagem

- Compreender a arquitetura do SAP Ariba SLP.
- Entender o funcionamento do Supplier 360 Profile.
- Aprender os mecanismos de sincronização entre SAP Ariba e SAP ERP/S4HANA.
- Estudar o papel do Cloud Integration Gateway (CIG).
- Conhecer boas práticas de carga de dados mestres.
- Entender os riscos de inconsistências cadastrais e duplicidades de fornecedores.
- Criar um guia técnico reutilizável para futuras consultas.

---

# 📚 Curadoria de Fontes

As seguintes fontes foram carregadas e analisadas no NotebookLM:

## 1. SAP SLP Overview

**Link:**  
https://www.youtube.com/watch?v=iJrvGhwCSoQ

**Conteúdo estudado:**

- Supplier Lifecycle and Performance
- Supplier 360 Profile
- Supplier Qualification
- Supplier Registration

---

## 2. SAP Ariba Training Demo Session

**Link:**  
https://www.youtube.com/watch?v=VbZzYK3EcgI

**Conteúdo estudado:**

- Visão geral do SAP Ariba
- Procurement
- Supplier Management
- Fluxos de Compras

---

## 3. SAP Ariba | Procurement, Sourcing & Supplier Management Explained

**Link:**  
https://www.youtube.com/watch?v=DDjZQ0eEwbU

**Conteúdo estudado:**

- Processo Procure-to-Pay (P2P)
- Strategic Sourcing
- Supplier Collaboration
- Gestão de Contratos

---

## 4. SAP Ariba Demo | Learn Procurement & Sourcing in SAP Ariba

**Link:**  
https://www.youtube.com/watch?v=pJGNNevQEd4

**Conteúdo estudado:**

- Demonstração prática da plataforma
- Fluxos de aprovação
- Requisições de compra
- Catálogos

---

## 5. Ariba Overview - SLP Introduction

**Link:**  
https://www.youtube.com/watch?v=GO8ziNT5gdg

**Conteúdo estudado:**

- Introdução ao SLP
- Governança de fornecedores
- Evolução do SAP Ariba
- Supplier Lifecycle Management

---

# 🤖 Engenharia de Prompts

Durante os estudos foram realizados diversos testes de prompts para explorar a capacidade do NotebookLM em consolidar informações técnicas provenientes de múltiplas fontes.

---

## Prompt 1

### Pergunta

> Act as an SAP Solutions Architect. Explain how the SupplierConsolidated.csv file must be populated, focusing on the importance of the smbpid field to prevent duplicate Business Partners in S/4HANA during bidirectional synchronization.

### Resposta Obtida

O NotebookLM explicou que o campo **smbpid** atua como identificador único do fornecedor durante os processos de sincronização entre SAP Ariba e ERP.

### Aprendizado

A ausência ou inconsistência deste campo pode resultar na criação de fornecedores duplicados no ERP, gerando problemas de governança e integridade dos dados.

---

## Prompt 2

### Pergunta

> Explain how incremental supplier loads work in SAP Ariba SLP and identify common data quality risks.

### Resposta Obtida

O NotebookLM destacou que cargas incrementais processam apenas registros alterados desde a última sincronização.

### Aprendizado

Foi possível compreender a importância da qualidade dos dados mestres, principalmente campos obrigatórios como e-mail, identificadores externos e informações cadastrais.

---

## Prompt 3

### Pergunta

> Describe the role of Cloud Integration Gateway (CIG) in SAP Ariba integrations.

### Resposta Obtida

O NotebookLM apresentou o CIG como a principal camada de integração entre SAP Ariba e sistemas ERP.

### Aprendizado

Entendi como o CIG simplifica mapeamentos, monitoramento de transações e sincronização de dados entre ambientes cloud e on-premise.

---

# ⚠️ Cicatrizes e Troubleshooting

Durante o estudo foram identificados cenários reais que podem causar falhas em projetos SAP Ariba.

## 1. Duplicidade de Unidades de Medida

### Problema

Duplicação de chaves externas no arquivo:

```text
UnitsOfMeasureMap.csv
```

### Impacto

O sistema mantém apenas a última ocorrência encontrada.

### Aprendizado

Validar previamente os arquivos de carga para evitar inconsistências.

---

## 2. Divergência de Arredondamento de Faturas

### Problema

Diferenças de arredondamento entre fornecedor e sistema.

### Impacto

Falhas de validação e rejeições automáticas de faturas.

### Aprendizado

Configurar corretamente os parâmetros de tolerância para arredondamento.

---

## 3. Exclusão Involuntária de Dados

### Problema

Envio de campos vazios em cargas de dados mestres.

Exemplo:

```text
CustomDomainValue
```

### Impacto

Remoção automática de informações previamente cadastradas.

### Aprendizado

Realizar validações antes da importação dos arquivos.

---

# 📘 Miniguia de Estudo

## SAP Ariba SLP

O Supplier Lifecycle and Performance (SLP) é responsável pela gestão completa do ciclo de vida dos fornecedores.

### Principais funcionalidades

- Cadastro de fornecedores
- Onboarding
- Qualificação
- Avaliação de risco
- Gestão documental
- Supplier 360 Profile

---

## Supplier 360 Profile

O Supplier 360 centraliza:

- Dados cadastrais
- Certificados
- Dados bancários
- Contatos
- Avaliações
- Histórico do fornecedor

### Objetivo

Disponibilizar uma visão única e consolidada do fornecedor.

---

## Cloud Integration Gateway (CIG)

O CIG é responsável pela integração entre:

- SAP Ariba
- SAP ECC
- SAP S/4HANA

### Benefícios

- Integração padronizada
- Menor esforço de desenvolvimento
- Monitoramento centralizado
- Maior rastreabilidade das transações

---

## SupplierConsolidated.csv

Arquivo responsável por consolidar diversas informações do fornecedor em uma única carga.

### Campo Crítico

```text
smbpid
```

Função:

Identificar o fornecedor como um Business Partner já existente no ERP, evitando duplicidades.

---

# 📖 Glossário

| Termo | Definição |
|---------|------------|
| SLP | Supplier Lifecycle and Performance |
| CIG | Cloud Integration Gateway |
| ERP | Enterprise Resource Planning |
| Supplier 360 | Visão consolidada do fornecedor |
| smbpid | Identificador único do fornecedor |
| Partition | Identificação única da instância Ariba |
| Incremental Load | Carga apenas das alterações realizadas |
| Supplier Qualification | Processo de qualificação de fornecedores |
| Business Partner | Cadastro mestre de fornecedor no ERP |
| Master Data | Dados mestres utilizados pelos sistemas corporativos |

---

# 🔄 Prompts Reutilizáveis

## Governança de Dados

> List the mandatory fields required in SupplierConsolidated.csv to guarantee successful synchronization with SAP ERP.

---

## Integração

> Explain how Cloud Integration Gateway manages supplier synchronization between SAP Ariba and SAP S/4HANA.

---

## Troubleshooting

> Identify common causes of supplier load failures in SAP Ariba SLP.

---

## Arquitetura

> Explain the relationship between Supplier 360 Profile, SLP and ERP master data.

---

## Consultoria SAP Ariba

> Act as an SAP Ariba Consultant and propose best practices to avoid duplicate supplier records.

---

# 💼 Aplicação Prática

Os conhecimentos adquiridos neste estudo possuem aplicação direta em atividades realizadas no suporte e administração SAP Ariba, incluindo:

- Gestão de usuários;
- Administração de fornecedores;
- Governança de dados mestres;
- Cargas de arquivos CSV;
- Integrações SAP ERP x SAP Ariba;
- Troubleshooting de cargas;
- Supplier Lifecycle Management;
- Processos Procure-to-Pay (P2P).

---

# ✅ Conclusão

A utilização do NotebookLM permitiu consolidar conhecimento técnico a partir de múltiplas fontes, facilitando a compreensão de conceitos relacionados ao SAP Ariba SLP, integração via CIG e governança de dados mestres.

Além da geração de resumos e análises, a ferramenta contribuiu para identificar riscos, boas práticas e cenários reais encontrados em projetos corporativos, demonstrando seu potencial como ferramenta de aprendizagem ativa e apoio à capacitação profissional.

---

## 👨‍💻 Autor

**Joel Heanna Reis**

Profissional de Tecnologia com atuação em SAP Ariba, integrações corporativas, automação de processos, desenvolvimento Java e Python, utilizando Inteligência Artificial como apoio à aprendizagem contínua e resolução de problemas de negócio.
