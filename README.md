# Grade Clara

SDK para revisar uma grade de eventos sem depender de planilhas manuais. Detecta conflitos de salas, palestrantes e equipamentos e explica o intervalo faltante entre atividades.

## Veja o retorno

Na [agenda fictícia](sample.json), uma oficina começa cinco minutos depois da anterior na sala Vereda. Com dez minutos de preparação configurados, o SDK retorna um problema de cinco minutos e identifica as duas sessões. A [saída do mesmo teste](resultado.json) mostra quatro ocorrências, incluindo um palestrante e um equipamento com reservas simultâneas. Os dados da amostra são fictícios.

```js
import { findConflicts } from './grade-clara.mjs';
const ocorrencias = findConflicts(sessoes, { roomTurnaroundMinutes: 10 });
```

Os horários usam ISO 8601 com offset explícito. O módulo compara instantes por UTC, usa identificadores em vez de dados pessoais e funciona sem rede em Node.js 20+ e navegadores com módulos ES. O SDK recebe sessões já materializadas. A integração que o chama é responsável por expandir recorrências.

## Licença para um produto

**R$790** para incorporar a versão 1.x em um produto comercial. A entrega inclui módulo JavaScript, tipos TypeScript, fontes, testes, exemplos e 30 dias de respostas sobre a integração por escrito. Atualizações 1.x publicadas estão incluídas. A licença cobre redistribuição dentro do produto identificado no pedido. O SDK avulso segue reservado.

[Solicitar compra ou avaliação técnica](https://github.com/Briangce/grade-clara/issues/new?template=licenca.yml). Use apenas o nome do produto ou um identificador público. Os detalhes do pedido e as instruções de pagamento são combinados em particular, depois da confirmação do escopo.

Desenvolvido com assistência de IA e testes automatizados, incluindo comparação com um verificador independente para 50 grades sintéticas.
