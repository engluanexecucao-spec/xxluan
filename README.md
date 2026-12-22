# RDO – Diário de Obra

Aplicativo web em um único arquivo (`rdo-obra.html`) para gestão de obra: diário de obra, borderôs de pagamento, folha, cronograma físico-financeiro e painel de acompanhamento planejado × executado.

Desenvolvido por **Luan Custódio dos Santos**, engenheiro civil.

## Módulos

- **Diário de obra (RDO)** – relatório do dia, condições, equipe, equipamentos com horímetro, atividades e fotos; geração do RDO em PDF.
- **Medição** – acompanhamento por atividade, com acesso ao diário de cada dia para correção.
- **Borderô semanal** – lançamentos de fornecedores, confirmação de pagamento (Pago / Não pago) com comprovante e encerramento da semana.
- **Borderô da folha** – quinzenas, custo fixo e alimentação (marmitas), com recibos e comprovantes.
- **Pastas** – meses do borderô, meses da folha, alimentação e pagamentos por fornecedor, com orçamento, pagamento e nota fiscal de cada lançamento; download em lote (zip).
- **Aprovações e pedidos** – fluxo borderô → aprovação → pedido → controle de recebimento.
- **Cronograma** – fluxo mensal projetado × executado por item, com percentuais por mês e faixas de etapa.
- **Painel** – projeção por mês/semana, indicadores, gráfico de Gantt e lista de lançamentos com documentos.
- **Kanban** – acompanhamento de tarefas e alertas.
- **Cadastros e acessos** – fornecedores, equipamentos, atividades, serviços, materiais, obras, contratos e permissões por aba.
- **Relatórios** – exportação em PDF, Word e Excel e compartilhamento por WhatsApp.

## Como usar

Abra `rdo-obra.html` em um navegador atualizado (Chrome, Edge, Safari ou Firefox), no computador ou no celular.

> **Observação:** o armazenamento em nuvem e a sincronização entre usuários funcionam quando o app roda como artefato no Claude. Aberto diretamente do arquivo ou pelo GitHub Pages, o app funciona sem sincronização e sem os dados da obra.

## Estrutura

```
rdo-obra.html            # aplicativo (sem dados)
rdo-obra-completo.html   # aplicativo com todos os dados lançados até 21/12/2026 (abre pronto, sem internet)
anexos/                  # notas fiscais, comprovantes, orçamentos e fotos usados pelo app completo
dados/dados.json         # cópia dos dados (1.605 registros) no formato do banco do app
README.md                # este arquivo
```

## Dados

`rdo-obra-completo.html` e `dados/dados.json` contêm os dados da obra: empreendimento, borderôs, folha, alimentação, fornecedores, funcionários, cronograma, medições, diário, Kanban, pedidos e cadastros. **Mantenha este repositório privado.**

Os anexos ficam na pasta `anexos/`. Para abrir o app completo com os documentos, baixe o repositório inteiro (**Code → Download ZIP**), descompacte e abra `rdo-obra-completo.html` mantendo a pasta `anexos/` ao lado dele.
