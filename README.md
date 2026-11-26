# 🧪 NEXUS ERP — Sistema de Gestão Industrial & Logística Química

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Status](https://img.shields.io/badge/Status-Portfólio_Acadêmico-bf5af2?style=for-the-badge)

</div>

---

## 🎯 Sobre o Projeto

**NEXUS ERP** é um sistema de **Enterprise Resource Planning (ERP) Industrial** completo e autoral, desenvolvido para simular as operações complexas de uma **multinacional de produtos químicos em larga escala**.

O projeto combina uma arquitetura de pipeline inspirada em soluções corporativas como **Salesforce e TOTVS**, com interface exclusiva em **Dark Mode com Azul Neon (Glow Effect)**.

> 🎓 Projeto desenvolvido como portfólio acadêmico — 2° Semestre de ADS na **Faculdade Impacta Tecnologia**

---

## ✨ Funcionalidades Principais

### 🔐 Hierarquia de Permissões — RBAC
Sistema completo de Role-Based Access Control com 4 níveis de acesso corporativo:

| Cargo | Permissões |
|---|---|
| **Vendedor** | Visualização do painel geral |
| **Auditor Fiscal** | Emissão de notas fiscais com cálculo de ICMS/IPI |
| **Logística** | Despacho de carga, frota e baixa de estoque |
| **Diretor Geral** | Acesso completo a todos os módulos |

### 🧾 Módulo Fiscal
- Input dinâmico de alíquotas **ICMS** e **IPI** em tempo de execução
- Cálculo automático de `valor_impostos` e `valor_final_nota`
- Registro auditado na tabela `notas_fiscais`

### 🚛 Módulo Logístico
- Vinculação de pedido com transportadora, placa, rota e classe de risco químico
- Despacho com ou sem seguro de carga ativo
- Finalização automática do status do pedido

### 📦 Estoque Real-Time
- Monitor de silos químicos com volume em toneladas
- **Baixa automatizada:** no momento exato do despacho, o volume é deduzido do banco de dados

### 📊 Painel Gerencial
- Dashboard macro com contagem de pendências por setor (ADM / Fiscal / Logística)
- Visão em tempo real para monitoramento remoto

---

## 🛠️ Stack Técnica

```
Backend:   Python 3 + Flask Framework
Database:  MySQL (local) / Aiven Cloud DB (produção)
Connector: mysql-connector-python
Frontend:  HTML5 + CSS3 Custom Dark Neon + Bootstrap 5 Icons
Auth:      Flask Sessions (simulador RBAC)
API:       REST endpoint para sincronização com sistemas externos
```

---

## 🗄️ Modelagem do Banco de Dados (MySQL)

```sql
-- 5 tabelas com integridade referencial completa
produtos          → Silos químicos (nome, fórmula, estoque em toneladas)
clientes          → Carteira ativa de clientes/representantes
pedidos           → Tracking de cada ordem de venda (status, vendedor, valor)
notas_fiscais     → Registro fiscal com ICMS/IPI e valor final
logistica_cargas  → Auditoria de frota: placa, rota, peso, seguro, timestamps
```

---

## 🚀 Como Executar Localmente

```bash
# 1. Crie as tabelas no MySQL Workbench (rode o script SQL do projeto)

# 2. Instale as dependências
pip install Flask mysql-connector-python

# 3. Configure as variáveis de ambiente (ou edite app.py)
set MYSQL_HOST=localhost
set MYSQL_USER=root
set MYSQL_PASSWORD=sua_senha
set MYSQL_DB=erp_quimico

# 4. Inicie o servidor
python app.py
```

Acesse em: `http://127.0.0.1:5000`

---

## 📂 Estrutura do Projeto

```
erp_quimico/
├── 📄 app.py                 # Servidor Flask — rotas, lógica de negócio, API
├── 📁 templates/
│   └── 📄 dashboard.html     # Interface Dark Neon (HTML5 + CSS3 + Jinja2)
├── 📋 requirements.txt       # Dependências
└── 🖼️  nexuscrm.jpg          # Screenshot do sistema
```

---

## 🔌 API de Integração

```http
POST /api/v1/sincronizar
Content-Type: application/json

{
  "produtos": [
    { "nome": "Ácido Sulfúrico", "estoque": 450.5 },
    { "nome": "Etanol Industrial", "estoque": 320.0 }
  ]
}
```

Permite que sistemas externos atualizem o estoque em tempo real via JSON.

---

## 👤 Autor

**Bruno Campos Martins** | Estudante de ADS — Faculdade Impacta Tecnologia  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bruno-campos-martins-9325b9381)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/brunocamposmartins5-max)
