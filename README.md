<div align="center">

# 🧰 Bartz Ferramentas de Fábrica

### 12 ferramentas que criei para automatizar o dia a dia da produção na Bartz Móveis: desenhos de CNC, planos de corte, relatórios, ERP e Promob

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX_·_Swing-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-3776AB?style=for-the-badge&logo=python&logoColor=white)
![IBM DB2](https://img.shields.io/badge/IBM_DB2-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)

> 🔒 **Código privado**: ferramentas internas da Bartz Móveis Planejados, cada uma num repositório privado. Este repositório reúne o que cada uma resolve e como foi feita. Posso demonstrar o código em entrevista.

</div>

---

## 🎯 Contexto

Numa fábrica de móveis planejados, os projetos saem do **Promob**, passam pelo **ERP** (IBM DB2) e viram **desenhos de máquina** (DXF, SCX, XML) e **planos de corte** em PDF. Entre um sistema e outro sobrava muito trabalho manual: corrigir desenhos, procurar arquivos em pastas de rede, montar relatórios em planilha, trocar versões de software.

Cada ferramenta abaixo nasceu de um pedido real de um setor da fábrica. A maioria roda **sozinha em segundo plano**, monitorando pastas de rede, e foi feita para aguentar o ambiente da fábrica: arquivos ainda sendo gravados, rede que cai e volta, várias pessoas usando ao mesmo tempo.

---

## 📐 Desenhos e máquinas CNC

| Ferramenta | O que resolve | Como funciona | Stack |
|---|---|---|---|
| **Automatizar Dobradiças** | Furação de dobradiça refeita à mão em cada porta | Abre os desenhos `.scx`, recalcula quantas dobradiças a porta precisa e onde ficam pelo comprimento da peça, mostra o antes e depois e grava com backup datado. Busca vários códigos de uma vez e aceita arrastar arquivos. Distribuído como `.exe` com Java embutido | Java 21 · Swing · jpackage |
| **Monitor de Furos CO_** | Desenhos chegando sem furação na máquina Nanxing | Dois monitores a cada 2 s: um separa os XML/SCX sem furo (ignorando peças com canal proibido) e o outro insere a furação e devolve o arquivo à pasta da máquina. Inicia com o Windows, sem janela | Python · `pythonw` |
| **Corrige Duplados** | Peças duplas de 37/31 mm desenhadas com espessura errada | Varre a pasta de desenhos e corrige a espessura do painel e das camadas de fresa/usinagem para 18/15 mm. Guarda o original, espelha o corrigido e mantém cache por tamanho e data para não reler arquivos | Java (arquivo único) |
| **Leitor de Desenhos** | Juntar à mão os desenhos de um projeto para o *nesting* | Lê o XML do projeto, extrai os códigos de desenho das peças e copia os arquivos (DXF, PDF, DWG) para a pasta de destino, com log. Parser em dois estágios: XML estrito e, se o arquivo vier quebrado, regex | Python · Tkinter (só biblioteca padrão) |
| **Limpador de Desenhos** | Pastas cheias de arquivos repetidos (`.dxf` + `.promob` com o mesmo nome) | Agrupa arquivos pelo nome base, com ou sem diferença de extensão, na mesma pasta ou em toda a árvore, e permite excluir direto da tabela | Python · Tkinter |
| **Backup de Desenhos** | Pasta de desenhos pesada deixando o sistema lento | Move os `.scx` com mais de 1 mês para uma pasta de backup com a mesma estrutura de subpastas, preservando a data original. Agendado no Windows | Java (arquivo único) |

## 🏭 Produção e chão de fábrica

| Ferramenta | O que resolve | Como funciona | Stack |
|---|---|---|---|
| **Programa Produção** | Planos de corte do ERP salvos com nomes genéricos e difíceis de achar | Monitora a pasta de rede, lê o PDF por coordenadas, descobre o número real do lote e renomeia o arquivo. Mostra os itens em tabela, com responsável, chapas usadas, prioridade e comentários. Vários operadores compartilham o estado por arquivos JSON na rede, com notificações na tela | Python (desktop) |
| **Visualizador de Borda** | Operador da coladeira de borda procurando o desenho de cada peça | O operador bipa a peça e o programa abre o PDF da borda correspondente na pasta de rede, consulta os dados no ERP e registra cada bipagem num histórico local | Java · Swing (FlatLaf) · SQLite · DB2 |
| **Relatório de XML** | Contagem manual de modelos por pedido para relatório | Monitora a pasta de XMLs de pedidos (`WatchService`), cruza as referências com a tabela de modelos e atualiza uma planilha Excel consolidada por grupo, ambiente e categoria. Tem versão em lote em Python | Java · Apache POI · Python · openpyxl |
| **Pedidos Liberados** | Relatório de pedidos liberados pedido ao TI toda vez | Consulta o ERP por período ou por número de pedido, mostra em tabela e imprime ou salva em PDF | Java · Swing · IBM DB2 |

## 🖥️ Promob

| Ferramenta | O que resolve | Como funciona | Stack |
|---|---|---|---|
| **Promob Version Manager** | Trocar a versão do Promob copiando pastas à mão | Escolhe a versão e o destino, copia em segundo plano sem travar a tela e limpa o cache de estruturas para evitar conflito. Lembra os caminhos usados | Java · JavaFX · AtlantaFX · MVC |
| **Monitor de Pasta Promob** | Arquivos de clientes gerados pelo Promob em pasta errada | Detecta cada arquivo novo (`WatchService`), espera ele terminar de ser gravado e move para o destino. Instalador e desinstalador em `.bat` e inicialização silenciosa com o Windows | Java · VBScript |

<div align="center">
  <img src="assets/promob-version-manager.jpg" width="55%" alt="Promob Version Manager" />
  <br/><sub>Promob Version Manager</sub>
</div>

---

## 🧠 Padrões que se repetem

- **Monitoramento de pasta** com `WatchService` ou *polling*, sempre esperando o arquivo terminar de ser gravado (retentativas ou idade mínima) antes de mexer nele.
- **Nunca perder o original:** backup datado antes de alterar qualquer desenho.
- **Resiliência de rede:** se a pasta compartilhada some, o programa espera e reconecta sozinho.
- **Execução invisível:** iniciam com o Windows via VBScript, `pythonw` ou Agendador de Tarefas.
- **Sem instalação no usuário:** `.exe` com Java embutido ou só biblioteca padrão do Python.
- **Configuração fora do código** (`.env` ou argumentos), sem senha ou caminho fixo.

---

## 🔗 Outros projetos da Bartz

| Projeto | Resumo |
|---|---|
| [OrçamentosPro](https://github.com/betolara1/OrcamentosPro-Showcase) | Orçamento automático a partir das pranchas em PDF |
| [Automação Promob](https://github.com/betolara1/Automacao-Promob-Showcase) | Robô que exporta DXF e XML do Promob 24/7 |
| [Bartz ERP API](https://github.com/betolara1/Bartz-ERP-API-Showcase) | API REST sobre o ERP em IBM DB2 |
| [Bartz Conferência](https://github.com/betolara1/Bartz-Conferencia-Showcase) | App Android de conferência de peças |
| [Bartz Pedidos Online](https://github.com/betolara1/Bartz-Pedidos-Online-Showcase) | Portal de pedidos dos lojistas |
| [API Pedidos ↔ ERP](https://github.com/betolara1/Bartz-API-Pedidos-ERP-Showcase) | Sincronização dos pedidos do site com o ERP |
| [Bartz Construção 3D](https://github.com/betolara1/Bartz-Construcao-3D-Showcase) | Planta 2D que vira cômodo 3D no navegador |
| [Bartz Base Técnica](https://github.com/betolara1/Bartz-Base-Tecnica-Showcase) | Catálogo técnico das peças especiais |
| [Bartz Analyzer](https://github.com/betolara1/Bartz-Analyzer-Showcase) | Validação e correção dos XMLs de pedidos |

---

<div align="center">

Desenvolvido por **Roberto Kantovitz Lara** · [LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)

</div>
