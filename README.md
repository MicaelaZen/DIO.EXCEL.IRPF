# DIO.EXCEL.IRPF
O que foi construído
Aba	Função
Menu	Índice das abas com número de registros e situação de cada uma. Também traz o passo a passo, a legenda de cores e os links úteis da Receita (como texto).
Contribuinte	Formulário com validações (CPF, e-mail, CEP, UF, banco) e uma coluna de conferência ao lado de cada campo.
Dependentes	CPF conferido automaticamente, idade em 31/12 e dedução anual.
Rendimentos	Classificação (tributável, isento ou exclusivo) e valor tributável calculados a partir do tipo escolhido.
Despesas	Saúde, plano de saúde, educação, PGBL, pensão e livro-caixa, com valor líquido de reembolso.
Bens_Direitos e Dividas	Saldos em 31/12 do ano anterior e do ano-calendário, com a variação calculada.
Checklist	Documentos a reunir, com status em lista e percentual de conclusão.
Resumo	Painel com 4 indicadores e 2 gráficos (deduções e rendimentos). Traz as deduções com seus limites, o comparativo entre deduções legais e desconto simplificado, o imposto a pagar ou restituir e a evolução patrimonial.
Parametros	Ano-calendário, tabela do IR, limites e listas que alimentam os menus suspensos.
Validações automáticas
CPF: é conferido pelos dígitos verificadores, por exemplo com =IF(...,"OK - CPF válido","Revisar - CPF inválido").
Documentos: CPF e CNPJ só aceitam números, com 11 ou 14 dígitos.
Datas e valores: as datas devem estar dentro do ano-calendário, e valores negativos são bloqueados.
Reembolso: não pode superar o valor pago.
Menus suspensos: os campos de escolha usam listas da aba Parametros.
Alertas visuais: células em amarelo são de entrada, e verde, vermelho e âmbar sinalizam o status.
Educação: o limite por pessoa é aplicado pela soma do beneficiário, não por linha.
Resultado com os dados de exemplo
Item	Valor
Rendimentos tributáveis	R$ 108.000,00
Deduções legais	R$ 33.961,66
Desconto simplificado	R$ 16.754,34
Imposto devido (deduções legais)	R$ 9.608,54
IRRF retido	R$ 7.200,00
Imposto a pagar	R$ 2.408,54
Pontos de atenção
Links no menu: não pude inserir hiperlinks internos. Para navegar, use Ctrl+PgDn e Ctrl+PgUp, ou selecione a célula da aba no Menu e use Ctrl+K, "Neste documento". Os endereços da Receita estão como texto para copiar e colar.
Valores de referência: a tabela anual do IR e os limites (dependente, instrução, desconto simplificado, PGBL) estão em Parametros, preenchidos de memória. Confirme no site da Receita para o seu ano-calendário e edite lá.
Estimativa: o cálculo não inclui carnê-leão, ganho de capital, rendimentos no exterior nem regras específicas de aposentados.
