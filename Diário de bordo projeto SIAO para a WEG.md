# Diário de bordo: projeto SIAO para a WEG

Dec 1, 2026 · @Rodrigo

Registro semanal do avanço da proposta de consultoria, uma entrada por aula, com o que foi feito, as decisões tomadas, as dificuldades e os próximos passos.

## Semana 1 · 10/11 · Requisitos, atores e casos de uso

**O que fizemos.** Partimos da apresentação inicial do SIAO, com o problema analisado pelo modelo de Laudon, e definimos o escopo do projeto e o cronograma de quatro entregas. Levantamos 8 requisitos funcionais, um ou dois por módulo, e 6 não funcionais típicos de chão de fábrica. Ampliamos a tabela de atores de 8 para 11, incluindo o fornecedor (externo) e dois atores do tipo sistema: sensores/CLPs e ERP corporativo. Modelamos 18 casos de uso em dois diagramas UML.

**Decisões.** Sensores e CLPs são atores, porque eles iniciam casos de uso sem ação humana, como o registro da parada (UC01) e o alerta preditivo (UC07). Usamos «include» para ligar alerta, ordem de serviço e reserva de peça, e «extend» para o pedido automático (UC13), que só ocorre quando o estoque fica abaixo do mínimo.

**Dificuldades.** Separar o que é caso de uso do que é comportamento interno do sistema: o cálculo do custo da parada, por exemplo, não virou caso de uso próprio, porque nenhum ator o pede diretamente.

**Próximos passos.** Escolher os casos de uso centrais para especificar e começar o diagrama de classes.

## Semana 2 · 17/11 · Especificação e classes

**O que fizemos.** Especificamos três casos de uso, um por módulo central: UC02 Classificar causa da parada, UC07 Emitir alerta preditivo e UC13 Gerar pedido de compra automático. Cada um tem atores, pré-condição, fluxo principal de 6 passos, 3 fluxos alternativos, pós-condição e uma regra de negócio. Em seguida, montamos o diagrama de classes, com 18 classes em dois diagramas: operação e preditiva, e manutenção, estoque e fornecedores.

**Decisões.** Fábrica, linha, máquina e sensor ficaram ligados por composição, porque a parte não existe sem o todo. O custo-hora virou uma classe com vigência, para que uma mudança de valor não altere paradas antigas. A OrdemServico ficou como ponto de encontro entre máquina, alerta, usuário e peças.

**Dificuldades.** Decidir onde fica a regra preditiva: ligamos a regra ao sensor, e não à máquina, porque cada tipo de sensor tem limites próprios. Os fluxos alternativos exigiram pensar em falhas reais, como o ERP fora do ar ou o fornecedor que não responde.

**Próximos passos.** Converter as classes em tabelas e desenhar as telas a partir dos casos de uso.

## Semana 3 · 24/11 · Banco de dados e telas

**O que fizemos.** Transformamos o diagrama de classes em um modelo lógico relacional com 19 tabelas, com tipos, chaves primárias e chaves estrangeiras. Desenhamos quatro mockups de tela, cada um ligado aos casos de uso que realiza: tablet do operador (UC02), painel gerencial (UC04, UC05), alertas preditivos (UC07, UC09, UC12) e portal do fornecedor (UC14, UC15).

**Decisões.** As duas relações muitos-para-muitos viraram tabelas associativas com chave composta: peca\_fornecedor, com prazo e preço por fornecedor, e item\_pedido. Por isso temos 19 tabelas para 18 classes. A coluna id\_alerta da ordem de serviço aceita nulo, já que nem toda ordem nasce de um alerta. A tabela leitura\_sensor usa chave BIGINT e partição por mês, por causa do volume e dos 5 anos de histórico.

**Dificuldades.** Manter as telas simples para o chão de fábrica: no tablet, limitamos a classificação a 2 toques e usamos botões grandes para uso com luva. Todos os números das telas são ilustrativos, porque não temos dados internos da WEG.

**Próximos passos.** Redesenhar o processo de negócio, documentar o processo utilizado e planejar a implantação.

## Semana 4 · 01/12 · Processo e proposta final

**O que fizemos.** Redesenhamos o processo de manutenção em raias (SIAO, manutenção, almoxarifado e fornecedor), do alerta do sensor ao fechamento da ordem com custo. Documentamos o processo utilizado no projeto, com as quatro iterações e os seis papéis da equipe. Montamos o plano de implantação em 5 fases e 18 meses, com 6 indicadores e 5 riscos com mitigação. Consolidamos tudo na proposta final de consultoria.

**Decisões.** O piloto será em uma linha de transformadores, o gargalo atual, e os módulos entram na ordem 1-2, 3 e 4, porque cada um depende dos dados do anterior. As metas foram tratadas como hipóteses a validar, com a McKinsey como referência.

**Dificuldades.** Fechar a proposta em 7 páginas sem perder os artefatos: os diagramas detalhados ficaram na apresentação, e a proposta resume cada um em tabelas.

**Balanço.** O processo iterativo funcionou porque cada entrega usou a anterior: atores e casos de uso viraram especificações, as especificações viraram classes, as classes viraram tabelas e telas, e tudo foi amarrado no processo de negócio e no plano de implantação.
