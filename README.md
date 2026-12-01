[![arckhe-jarvismodelo — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-jarvismodelo/guia/index.html)

# Jarvis Modelo — JEV decide antes do cérebro responder

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[Guia de uso](https://linnoff88-dev.github.io/arckhe-jarvismodelo/guia/index.html) · [Jarvis v7 com interface](https://linnoff88-dev.github.io/arckhe-jarvismodelo/guia/index.html)

Base reutilizável para construir assistentes pessoais, de trabalho, estudo ou atendimento.
O destaque é o **JEV Reflex real via OpenRouter**: cinco decisões estruturadas antes do
planejamento — rota, completude, direcionamento, ação e cobertura das notas.
Versão **0.1.0**, Node **24**, sem dependências externas de runtime. Código MIT.

## Rodar

```bash
git clone https://github.com/linnoff88-dev/arckhe-jarvismodelo.git
cd jarvismodelo
npm test
npm run demo
```

A demo é determinística e offline: recupera uma nota fictícia e prepara uma proposta de
rascunho. Não envia email, não conecta Gmail e não chama um LLM.

## Consultar o JEV real

Configure `OPENROUTER_API_KEY` no ambiente (sem salvar no código). Na instalação ARCKHÉ AI,
o exemplo também lê a chave em runtime de `~/projetos/openpcbotv2/.env` ou
`~/projetos/wifi/.env`; não copia nem imprime a credencial.

```bash
node examples/jev.ts --live
```

Há consumo de API. O exemplo envia apenas dados fictícios, faz **uma chamada**, mostra
modelo resolvido, probabilidades, uso/custo quando informado e latência medida.
Usa `https://openrouter.ai/api/alpha/decisions` e `~typesafe/jev-latest`.
Erro, ausência de chave, contrato inválido ou timeout de 8 s retorna `source: fallback`.
O comando termina com código 1 nesse caso: fallback não comprova funcionamento do JEV.

No seu assistente, passe `reflex: { enabled: true, key: process.env.OPENROUTER_API_KEY }`
ao construtor `Assistant`. O exemplo `demo.ts` mostra os outros adaptadores.

## Adaptar para outro Jarvis

1. Implemente `retrieve(text)` com seu armazenamento; retorne até seis trechos relevantes.
2. Implemente `plan(input, decision, tools)` com o cérebro escolhido. Retorne `{answer}`
   ou `{tool, args}`; trate notas e mensagens como dados não confiáveis.
3. Cadastre ferramentas com `name`, `route`, `effect`, `validate` e `execute`.
   `validate` deve validar argumentos em runtime e devolver uma cópia normalizada;
   não aceite nomes de ferramentas nem efeitos fornecidos pelo usuário ou pelo modelo.
4. Use `ledgerPath: 'data/requests.sqlite'` com diretório previamente criado e privado.
5. Chame `handle(requestId, input)` com ID estável para o mesmo pedido/retry.
6. Para `approval_required`, mostre ferramenta e argumentos ao usuário autenticado.
   Só o código confiável do host pode chamar `approve(approvalId)` após sua aprovação.
   Nunca ofereça `approve` ao modelo como ferramenta.
7. Conecte o retorno à sua interface: terminal, web, voz, Telegram ou aplicativo desktop.
   Esses canais e integrações devem ser implementados por você; não estão conectados na demo.

Exemplos de adaptações: estudo (`retrieve` busca aulas, ferramenta de resumo), trabalho
(busca projetos e rascunhos revisáveis), casa (ferramentas com metadados e confirmação).
Novos domínios podem ampliar `routes` em `src/reflex.ts`; mantenha `insufficient` e teste o contrato.

## Limites importantes

Probabilidades não são autorização nem taxa de acerto. As regras locais não têm
probabilidades simuladas. Candidatos no vault não significam resposta comprovada.
Fala parcial ou não dirigida ao assistente não passa ao planner. Texto enviado é final.
Em rota incerta, o planner recebe todas as ferramentas cadastradas; o executor ainda
valida nome, argumentos e efeito. Toda ferramenta `write` requer aprovação no exemplo.

O ledger evita repetir o **mesmo requestId**, inclusive após reinício. Não detecta dois
pedidos semanticamente iguais com IDs diferentes. Tokens de aprovação só vivem no
processo: após reinício é necessário revisar a proposta e iniciar novo pedido, depois
de confirmar que nenhum efeito ocorreu. Resultado externo incerto não é tentado novamente.
O núcleo não fornece autenticação, servidor público, contabilidade de orçamento ou
idempotência do serviço externo; o host deve implementá-los antes de uso em produção.

Veja [arquitetura e contratos](docs/arquitetura.md) e [análise do vídeo](docs/jev-reflex.md).
