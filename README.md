# Ponderada Jeff — Transformers: um Transformer para o abM

Nome: Bruno Frossard Silva  
Curso e turma: Engenharia da Computação — M 08  
Matrícula (RA): 202510290

## Como rodar os testes

Na pasta deste projeto:

```sh
python -m pip install -r requirements.txt
python -m pytest testes -q
```

Os 20 testes passaram, e o notebook foi executado com o RA acima. As saídas estão salvas nele e os valores consolidados estão em `resultados.json`. A variante gerada pelo RA tem `gap = 2` e `k = 2` símbolos.

## 1. Um Transformer resolve o abM melhor que uma RNN?

Não necessariamente. Tanto um Transformer quanto uma RNN podem resolver o abM; dizer que um resolve melhor exige definir o critério e as condições da comparação. Em termos de acurácia neste projeto, Transformer, RNN simples e LSTM tiveram 100% no teste com 16 símbolos, inclusive em cada faixa de distância avaliada. Treinados e testados em sequências de 40 símbolos, os três também alcançaram 100% em todas as faixas. Portanto, este experimento não mostra vantagem de acurácia do Transformer. Ele usou 17.314 parâmetros, contra 12.770 da RNN simples e 15.938 da LSTM; esses números não medem tempo de treino ou custo de inferência.

## 2. O que os seus próprios números sustentam, e o que não sustentam?

Os resultados sustentam que o Transformer completo aprendeu a regra na distribuição de teste usada: teve 100% de acurácia, respondeu ao novo símbolo do alvo em 100% das trocas no alvo e não mudou a resposta nas trocas de controle. A posição foi decisiva neste treino: sem codificação posicional, a acurácia caiu para 59,5%, igual à regra da maioria, e as previsões coincidiram com essa regra em 100% dos exemplos. No teste de 40 símbolos, os três modelos treinados para esse comprimento chegaram a 100%, enquanto a regra da maioria ficou em 56,55%.

Os números não sustentam que o Transformer generaliza bem para qualquer posição nova do `M`: quando treinado só com posições vistas, teve 100% nelas, mas 55,7% nas posições não vistas, perto dos 50% de acaso para dois símbolos. Também não sustentam superioridade geral sobre RNNs, nem conclusões sobre outros RAs, outros comprimentos, outras sementes, tempo de treino ou robustez fora dos experimentos executados. Os resultados vêm de uma variante e das execuções fixadas no notebook, sem repetição estatística entre sementes.
