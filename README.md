# Olá, eu sou o [Jocelio Ferreira de Oliveira]! 👋

### **Analista de Dados & BI | Desenvolvedor de Sistemas | Especialista Fiscal**
> Transformando complexidade tributária em inteligência de dados e sistemas automatizados.

Atualmente focado na otimização de processos e inteligência analítica na **Doni Manutenção**, unindo o rigor da área contábil com o poder da programação.

---

## 🛠️ Expertise & Stack Técnica

### **Data Analysis & Business Intelligence**
* **BI:** Power BI (DAX avançado, modelagem Star Schema), Tableau.
* **Dados:** SQL Server, PostgreSQL, ETL (Power Query, Python).
* **Domínio:** Dashboards de compliance fiscal, análise de carga tributária e KPIs de manutenção.

### **Programação de Sistemas**
* **Linguagens:** Python (Pandas, Numpy, Selenium, FastAPI), SQL, VBA.
* **Automação:** Web Scraping (RFB/SEFAZ), integração de APIs e automação de rotinas contábeis.
* **DevOps:** Git/GitHub, Docker, CI/CD básico.

### **Domínio de Negócio (Fiscal & Contábil)**
* Auditoria digital e cruzamento de obrigações acessórias (SPED Fiscal, EFD-Contribuições).
* Análise de regimes tributários (Simples Nacional, Lucro Presumido e Real).
* Recuperação de créditos e automação de conciliação contábil.

---

## 📈 Impacto e Projetos
* **Automação Fiscal:** Desenvolvimento de scripts em Python para captura e processamento de XMLs de NF-e/NFS-e.
* **BI para Tomada de Decisão:** Dashboards integrados ao ERP para monitoramento de impostos retidos e fluxo de caixa.
* **Sistemas Customizados:** Criação de ferramentas internas para a **Doni Manutenção** visando produtividade e redução de erros manuais.

---

## 📫 Vamos nos conectar?

* **LinkedIn:** [https://www.linkedin.com/in/jocelio-f-144430232/]
* **E-mail:** [jocelio.oliv@gmail.com]
* **Contatos:** [https://dvisit.com.br/jocelio-ferreira-de-oliveira-1-359211]
* **Localização:** Curitiba - PR

---
*“In God we trust; all others must bring data.” – W. Edwards Deming*## # 📑 Tax Data Engine: Automação e Inteligência Fiscal

Este projeto demonstra a aplicação de **Python** e **Engenharia de Dados** para resolver dores reais do setor contábil e tributário, como o processamento de grandes volumes de documentos fiscais.

## 🚀 Funcionalidades

* **XML Parser:** Leitura em massa de NF-e, NFS-e e CT-e utilizando `ElementTree` e `Pandas`.
* **Auditoria Digital:** Cruzamento automático de dados entre XML e registros do SPED Fiscal (ICMS/IPI).
* **Cálculo Tributário:** Motor de regras para validação de alíquotas de PIS/COFINS e retenções na fonte.
* **Integração BI:** Exportação de dados higienizados diretamente para o SQL Server, prontos para consumo no Power BI.

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** Python 3.10+
* **Bibliotecas:** `Pandas` (Manipulação), `XML.etree` (Parsing), `SQLAlchemy` (Database), `Python-Decouple` (Segurança).
* **Banco de Dados:** PostgreSQL / SQL Server.

## 📊 Exemplo de Output (BI)
O script gera uma tabela estruturada que permite análises como:
1. **Divergências de Alíquotas:** Identificação imediata de impostos pagos a maior ou a menor.
2. **Fluxo de Caixa Fiscal:** Projeção de impostos a recolher baseada na emissão de notas em tempo real.
3. **Compliance:** Verificação de validade jurídica das notas junto à SEFAZ via API.

   ## 🛠️ Expertise & Stack Técnica

### **Data Analysis & BI**
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

### **Programação & Automação**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

### **Domínio de Negócio (Tax & Accounting)**
![Fiscal](https://img.shields.io/badge/Fiscal-Tributário-blue?style=for-the-badge&logo=read-the-docs&logoColor=white)
![Contábil](https://img.shields.io/badge/Contabilidade-Compliance-darkgreen?style=for-the-badge&logo=files&logoColor=white)
![ERP](https://img.shields.io/badge/ERP-Doni_Manutenção-orange?style=for-the-badge)

---
*Desenvolvido para otimizar processos na MAP Mox Assessoriaa e Participações.*
-->
import xml.etree.ElementTree as ET
import pandas as pd
import os

def parse_nfe(xml_file):
    """
    Extrai dados chave de um XML de NF-e para análise fiscal.
    """
    tree = ET.parse(xml_file)
    root = tree.getroot()
    
    # O namespace da NF-e costuma ser http://www.portalfiscal.inf.br/nfe
    ns = {'nfe': 'http://www.portalfiscal.inf.br/nfe'}
    
    infNFe = root.find('.//nfe:infNFe', ns)
    if infNFe is None: return None

    # Extração de Campos Estratégicos
    dados = {
        'chNFe': infNFe.attrib['Id'][3:], # Chave de acesso
        'numero': infNFe.find('nfe:ide/nfe:nNF', ns).text,
        'data_emissao': infNFe.find('nfe:ide/nfe:dhEmi', ns).text[:10],
        'emitente_cnpj': infNFe.find('nfe:emit/nfe:CNPJ', ns).text,
        'valor_total': float(infNFe.find('nfe:total/nfe:ICMSTot/nfe:vNF', ns).text),
        'valor_icms': float(infNFe.find('nfe:total/nfe:ICMSTot/nfe:vICMS', ns).text),
        'valor_pis': float(infNFe.find('nfe:total/nfe:ICMSTot/nfe:vPIS', ns).text),
        'valor_cofins': float(infNFe.find('nfe:total/nfe:ICMSTot/nfe:vCOFINS', ns).text),
    }
    return dados

def main(pasta_xml):
    lista_notas = []
    
    # Loop pelos arquivos da pasta
    for arquivo in os.listdir(pasta_xml):
        if arquivo.endswith('.xml'):
            try:
                nota = parse_nfe(os.path.join(pasta_xml, arquivo))
                if nota: lista_notas.append(nota)
            except Exception as e:
                print(f"Erro ao ler {arquivo}: {e}")

    # Criando o DataFrame (O "ouro" para o BI)
    df = pd.DataFrame(lista_notas)
    
    # Exemplo de lógica fiscal: Alíquota Efetiva de ICMS
    df['aliquota_efetiva_icms'] = (df['valor_icms'] / df['valor_total'] * 100).round(2)
    
    print("📊 Processamento Concluído!")
    print(df.head())
    
    # Exportando para Excel (Para o setor contábil/fiscal)
    df.to_excel("relatorio_fiscal_doni_manutencao.xlsx", index=False)

if __name__ == "__main__":
    # Certifique-se de ter uma pasta 'notas' com XMLs de teste
    # main('caminho/para/seus/xmls')
    pass

    # 📑 Tax Data Engine: Automação e Inteligência Fiscal

Este projeto demonstra a aplicação de **Python** e **Engenharia de Dados** para resolver dores reais do setor contábil e tributário, como o processamento de grandes volumes de documentos fiscais.

## 🚀 Funcionalidades

* **XML Parser:** Leitura em massa de NF-e, NFS-e e CT-e utilizando `ElementTree` e `Pandas`.
* **Auditoria Digital:** Cruzamento automático de dados entre XML e registros do SPED Fiscal (ICMS/IPI).
* **Cálculo Tributário:** Motor de regras para validação de alíquotas de PIS/COFINS e retenções na fonte.
* **Integração BI:** Exportação de dados higienizados diretamente para o SQL Server, prontos para consumo no Power BI.

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** Python 3.10+
* **Bibliotecas:** `Pandas` (Manipulação), `XML.etree` (Parsing), `SQLAlchemy` (Database), `Python-Decouple` (Segurança).
* **Banco de Dados:** PostgreSQL / SQL Server.

## 📊 Exemplo de Output (BI)
O script gera uma tabela estruturada que permite análises como:
1. **Divergências de Alíquotas:** Identificação imediata de impostos pagos a maior ou a menor.
2. **Fluxo de Caixa Fiscal:** Projeção de impostos a recolher baseada na emissão de notas em tempo real.
3. **Compliance:** Verificação de validade jurídica das notas junto à SEFAZ via API.

---
import xml.etree.ElementTree as ET
import pandas as pd
import os

def parse_nfe(xml_file):
    """
    Extrai dados chave de um XML de NF-e para análise fiscal.
    """
    tree = ET.parse(xml_file)
    root = tree.getroot()
    
    # O namespace da NF-e costuma ser http://www.portalfiscal.inf.br/nfe
    ns = {'nfe': 'http://www.portalfiscal.inf.br/nfe'}
    
    infNFe = root.find('.//nfe:infNFe', ns)
    if infNFe is None: return None

    # Extração de Campos Estratégicos
    dados = {
        'chNFe': infNFe.attrib['Id'][3:], # Chave de acesso
        'numero': infNFe.find('nfe:ide/nfe:nNF', ns).text,
        'data_emissao': infNFe.find('nfe:ide/nfe:dhEmi', ns).text[:10],
        'emitente_cnpj': infNFe.find('nfe:emit/nfe:CNPJ', ns).text,
        'valor_total': float(infNFe.find('nfe:total/nfe:ICMSTot/nfe:vNF', ns).text),
        'valor_icms': float(infNFe.find('nfe:total/nfe:ICMSTot/nfe:vICMS', ns).text),
        'valor_pis': float(infNFe.find('nfe:total/nfe:ICMSTot/nfe:vPIS', ns).text),
        'valor_cofins': float(infNFe.find('nfe:total/nfe:ICMSTot/nfe:vCOFINS', ns).text),
    }
    return dados

def main(pasta_xml):
    lista_notas = []
    
    # Loop pelos arquivos da pasta
    for arquivo in os.listdir(pasta_xml):
        if arquivo.endswith('.xml'):
            try:
                nota = parse_nfe(os.path.join(pasta_xml, arquivo))
                if nota: lista_notas.append(nota)
            except Exception as e:
                print(f"Erro ao ler {arquivo}: {e}")

    # Criando o DataFrame (O "ouro" para o BI)
    df = pd.DataFrame(lista_notas)
    
    # Exemplo de lógica fiscal: Alíquota Efetiva de ICMS
    df['aliquota_efetiva_icms'] = (df['valor_icms'] / df['valor_total'] * 100).round(2)
    
    print("📊 Processamento Concluído!")
    print(df.head())
    
    # Exportando para Excel (Para o setor contábil/fiscal)
    df.to_excel("relatorio_fiscal_doni_manutencao.xlsx", index=False)

if __name__ == "__main__":
    # Certifique-se de ter uma pasta 'notas' com XMLs de teste
    # main('caminho/para/seus/xmls')
    pass
*Desenvolvido para otimizar processos.*

Termo Fiscal	O que significa para o Código	Aplicação no Projeto
XML da NF-e	Um arquivo semi-estruturado complexo.	Parsing via ElementTree e mapeamento de tags.
Compliance	Validação de integridade e regras de negócio.	Testes unitários para verificar alíquotas e cálculos.
SPED	Um grande volume de dados relacionais em texto.	Processamento de Big Data e limpeza via Pandas.
Regime Tributário	Variáveis de entrada que mudam a lógica do cálculo.	Arquitetura de código baseada em regras (Rule Engine).

1. Dashboard de Compliance e Auditoria Digital (O "Pente Fino")
Este dashboard busca divergências entre o que foi comprado/vendido e o que foi calculado de imposto.

KPIs Principais:

Alíquota Efetiva vs. Nominal: Identifica se o imposto pago está condizente com o regime tributário.

Notas Sem Manifesto: XMLs recebidos mas não confirmados no sistema.

Divergência de CST/CFOP: Alerta para mercadorias com códigos de operação errados.

Visual Sugerido: Um gráfico de dispersão (Scatter Chart) onde pontos fora da linha mostram notas com alíquotas erradas.

2. Dashboard de Planejamento Tributário e Fluxo de Caixa
Focado em ajudar o dono da empresa ou o CFO a prever quanto de caixa será necessário para impostos.

KPIs Principais:

Projeção de DARF: Quanto a empresa vai pagar de PIS/COFINS/IRPJ no próximo vencimento.

Tax Burn Rate: Percentual do faturamento que está sendo consumido por tributos.

Créditos Acumulados: Valor disponível para compensação (ICMS/PIS/COFINS).

Visual Sugerido: Gráfico de cascata (Waterfall) mostrando o Faturamento Bruto e as "deduções" de cada imposto até chegar no Líquido.

3. Dashboard de Operações e Manutenção (Foco Doni Manutenção)
Unindo os dados da operação com o impacto contábil.

KPIs Principais:

Custo de Insumos com Recuperação: Valor real das peças de reposição descontando os créditos fiscais.

ISS por Município: Controle de retenções para serviços prestados em diferentes cidades.

Eficiência de Compras: Análise de fornecedores que geram maior crédito tributário.

Visual Sugerido: Mapa coroplético (mapa de calor) mostrando onde a carga de ISS está mais alta.

📝 Como descrever isso no seu GitHub (Seção Projetos)
Copie e cole este formato para cada dashboard que você quiser destacar:

📊 Projeto: Dashboard de Gestão Fiscal Estratégica
Ferramentas: Power BI, SQL Server, Python (ETL).

Problema: A empresa possuía dificuldade em visualizar a carga tributária real e identificar erros de parametrização fiscal no ERP.

Solução: Desenvolvi um pipeline em Python que extrai XMLs e dados do banco SQL, processando as regras de negócio contábeis no Power BI.

Resultado:

Redução de 15% em erros de lançamento fiscal.

Identificação de créditos não aproveitados em meses anteriores.

Visualização em tempo real do passivo tributário.
