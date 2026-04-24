# Regras de Negócio

### RN01 - Valores decimais
Todos os valores financeiros cadastrados devem aceitar casas decimais.

### RN02 - Formato monetário obrigatório
Todo valor financeiro deve ser exibido com o símbolo da moeda no formato `€1.875,85`.

### RN03 - Login obrigatório
Nenhuma funcionalidade financeira pode ser acessada sem login válido.

### RN04 - Budget mensal por categoria
O budget deve ser configurado individualmente por categoria e considerado em base mensal.

### RN05 - Alertas por percentual de consumo
Os alertas devem ser disparados quando o consumo atingir ou ultrapassar 50% e 90% do budget da categoria.

### RN06 - Ajuste imediato de budget
Ao alterar o budget de uma categoria, o sistema deve recalcular imediatamente os percentuais de consumo e os alertas correspondentes.

### RN07 - Soma consolidada de despesas
O gasto acumulado geral deve considerar a soma de todas as categorias de despesa.

### RN08 - Comparação mensal
As comparações devem considerar sempre o mês atual em relação ao mês imediatamente anterior, tanto no consolidado geral quanto por categoria.
