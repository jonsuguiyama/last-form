> [!IMPORTANT]
> ## O LastForm deu tão certo que evoluiu e virou um SaaS
>
> Este repositório guarda a primeira versão. Hoje o LastForm é um serviço em repositório privado, e agora conta com:
>
> - Preenchimento de formulários de vaga com um clique, a partir do seu currículo em PDF ou .docx.
> - Entende o que cada campo pede, em vez de só copiar um dado salvo: separa nome, telefone e endereço conforme o formulário e responde perguntas como "Por que você quer essa vaga?" com base no seu perfil.
> - Funciona em qualquer site de vagas, sem integração específica, e traduz as respostas para o idioma do formulário.
> - A IA aprende com as suas respostas e correções: o que você responde uma vez fica salvo e é reaproveitado nas próximas candidaturas, quando a mesma pergunta aparecer de novo.
> - Escolha da IA: Gemini ou Groq, na sua própria conta. No plano Pro a IA fica por nossa conta, e você não precisa cadastrar a sua própria chave de API.
> - Criptografia de ponta para armazenar dados sensíveis com toda segurança, no plano Pro.
> - Revisão de cada campo antes de enviar: nada vai sem a sua aprovação.
> - Português e inglês.
>
> Dá para começar de graça, sem cartão: são 10 preenchimentos por mês. O plano Plus libera até 500 preenchimentos por mês, e o Pro, até 1000.
>
> **Conheça mais em [lastform.com.br](https://lastform.com.br).**

## Como o novo LastForm foi feito

A primeira versão, descrita mais abaixo, era uma extensão que rodava inteira dentro do navegador: o currículo era lido localmente com pdf.js, o Gemini (plano gratuito) mapeava os campos, e tudo ficava em `chrome.storage.local`. Funcionou bem como prova de que a ideia se sustenta. Também deixou claros os limites desse desenho: sem conta, nada acompanha a pessoa entre computadores, não há como saber onde o preenchimento falha, e tudo depende da chave gratuita de quem usa. O novo LastForm nasceu para resolver isso.

### Primeira versão e versão atual

| | Primeira versão (este repositório) | LastForm hoje |
|---|---|---|
| Onde roda | Só no navegador | Extensão, site e servidor próprio |
| Conta | Não existe | E-mail e senha, login com Google, GitHub e LinkedIn |
| Currículo | PDF lido localmente com pdf.js | PDF e DOCX lidos no servidor, com revisão da pessoa antes de salvar |
| Dados | `chrome.storage.local` | PostgreSQL |
| IA | Gemini gratuito, com a chave da pessoa | Gemini ou Groq com a chave da pessoa, ou a IA do LastForm no plano Pro |
| Respostas novas | Salvas só no navegador | A IA aprende com as suas respostas e as reaproveita nas próximas vagas |
| Dados sensíveis | Não tratados | Criptografia de ponta para armazenar com toda segurança, só no Pro e só com consentimento |
| Falhas | Sem registro | Telemetria de falhas agrupadas para corrigir o que realmente quebra |
| Idiomas | Português | Português e inglês |
| Cobrança | Não existe | Planos Free, Plus e Pro, com preço regional |

### As três peças

O produto tem três partes que se falam por uma API.

| Peça | Tecnologia | Onde roda |
|---|---|---|
| Servidor | Node 24, Fastify 5, Drizzle ORM, PostgreSQL, Better Auth, Stripe | Railway |
| Site | Next.js 16 (App Router), React 19, next-intl, Tailwind 4 | Railway, atrás da Cloudflare |
| Extensão | Manifest V3, Vite 8 com crxjs, React 19 | No navegador da pessoa, pela Chrome Web Store |

### Tecnologias implementadas

Tudo é escrito em TypeScript, nas três peças.

**Servidor (API)**
- Node 24 e Fastify 5 como base HTTP, com `@fastify/cors` para as origens confiáveis, `@fastify/rate-limit` para limitar pedidos por IP e `@fastify/multipart` para uploads.
- PostgreSQL com Drizzle ORM e drizzle-kit. São 45 tabelas, uma pasta de esquema por domínio e migrações versionadas, aplicadas antes de cada publicação.
- Better Auth para e-mail e senha, verificação de e-mail, troca de senha e login com Google, GitHub e LinkedIn.
- Stripe para cobrança: checkout hospedado, assinaturas, pacotes, cupons e webhook.
- AWS SDK (S3) apontado para o Cloudflare R2, com endereços assinados para o envio direto do currículo.
- `mammoth` e `jszip` para ler DOCX e extrair o texto dos currículos.
- Gemini e Groq como provedores de IA, com uma cadeia de modelos de reserva para o caso de um deles falhar.
- Criptografia dos dados sensíveis e das chaves de IA guardadas pela pessoa, com chave própria no servidor.
- `pino` para logs, OpenTelemetry para rastreamento e um serviço agendado para o relatório diário de operação.
- Integração com o Emissor Nacional para nota fiscal de serviço, com assinatura digital (`node-forge`, `xml-crypto`, `@xmldom/xmldom`).
- Vitest para testes.

**Site**
- Next.js 16 (App Router) e React 19.
- `next-intl` para português e inglês, Tailwind 4 para o visual e o cliente do Better Auth para a sessão.
- Preço estimado pelo país da pessoa, seguindo o poder de compra local.
- Painel da conta, onboarding, revisão do currículo, tela de consentimento, Ajuda em menu guiado e painel de administração (convites, descontos, funil e bloqueios).
- Vitest, Playwright para testes de ponta a ponta e ESLint.

**Extensão**
- Manifest V3, React 19 e Vite com o plugin crxjs.
- Content script com Shadow DOM, para que o painel de revisão não herde o CSS do site da vaga.
- Leitor de formulário (rótulo, tipo, limite de caracteres, obrigatoriedade), correspondência sem IA para os campos conhecidos, tratamento de campos condicionais, de menus personalizados e de seções que se repetem.
- Vitest, Testing Library, jsdom e oxlint, com empacotamento para a Chrome Web Store.

**Infraestrutura**
- Railway com serviços separados para API, site e rotina agendada, e PostgreSQL na rede privada.
- Cloudflare na frente do site e da API, e Cloudflare R2 para os arquivos temporários.
- Resend para o envio e o recebimento de e-mails do domínio, Umami para visitas nas páginas públicas, Docker para o ambiente local e Chrome Web Store para distribuir a extensão (Chrome e Brave).

### Do currículo ao perfil

A pessoa envia o PDF ou o DOCX pelo site. O arquivo vai direto da página para o Cloudflare R2, por um endereço assinado, sem passar pelo servidor. A API enfileira um trabalho de leitura, extrai o texto, entrega ao modelo de IA e recebe de volta um rascunho estruturado com experiências, formação, habilidades e contatos. A pessoa revisa campo a campo, e só então o perfil é gravado. O arquivo some do R2 assim que a leitura termina.

Um cuidado que vale citar é separar nome próprio de sobrenome. "João Pedro da Silva Santos" vira nome "João Pedro" e sobrenome "da Silva Santos". Quem decide isso é a IA, uma única vez, na leitura do currículo. O sistema nunca adivinha na hora de preencher, porque qualquer regra baseada em palavras erra com nomes compostos. A pessoa confere o resultado e ele não é recalculado depois.

### Do perfil ao formulário

Na página da vaga, a extensão lê o formulário (rótulo, tipo, limite de caracteres e se o campo é obrigatório) e resolve primeiro, sem IA, tudo o que já se sabe com certeza: nome, sobrenome, e-mail, telefone, cidade, links e CPF salvo. Só o que sobra vai para a IA, pelo servidor. O resultado aparece em um painel de revisão dentro da própria página, com cada valor editável. Campos obrigatórios sem resposta ficam em destaque e bloqueiam o botão de preencher. A extensão só escreve na página depois que a pessoa clica, e nunca aperta o botão de avançar ou de enviar a candidatura. Ela também não guarda nada além do login: perfil e respostas vêm da API a cada uso.

Seções que se repetem, como "Adicionar experiência" e "Adicionar formação", são agrupadas pelo significado dos campos que as antecedem, e não pela estrutura de HTML ao redor do botão, que muda de site para site.

### Por que a IA fez toda a diferença

Formulário de vaga não tem padrão. Cada empresa e cada sistema de recrutamento chama o mesmo campo de um jeito, pede coisas em ordem diferente, impõe limites de caracteres diferentes e mistura perguntas objetivas com perguntas abertas, como "Por que você quer trabalhar aqui?". Um preenchedor baseado só em regras precisa de uma regra nova para cada variação, e sempre perde para a próxima que aparece.

O LastForm usa IA para entender o que cada campo pede antes de decidir a resposta. Um preenchimento comum apenas copia um dado salvo para o campo.

| | Preenchimento comum | LastForm |
|---|---|---|
| Preenche nome e e-mail | Sim | Sim |
| Preenche LinkedIn e portfólio | Sim | Sim |
| Separa nome, telefone e endereço conforme o formulário pede | Não | Sim |
| Responde perguntas como "Por que você quer essa vaga?" com base no seu perfil | Não | Sim |
| Funciona em qualquer site de vagas, sem integração específica | Não | Sim |
| Traduz as respostas para o idioma do formulário | Não | Sim |
| Aprende com as suas correções | Não | Sim |

A IA muda o jogo em quatro pontos:

1. Ela entende o campo pelo contexto. Um campo chamado "Pretensão", "Expectativa" ou "Faixa desejada" é reconhecido pelo que significa, e não pelo nome exato.
2. Ela lê o currículo em qualquer layout. PDFs e DOCX têm colunas, ícones e datas escritas de mil formas, e a IA devolve tudo em campos estruturados que o resto do sistema consegue usar.
3. Ela adapta o texto ao espaço disponível, respeitando o limite de caracteres de cada campo.
4. Ela responde perguntas abertas com base no que está no perfil, e a pessoa revisa antes de qualquer coisa ir para a página.

Mesmo assim, a IA não é usada onde não precisa. Dados que o sistema já conhece com certeza (nome, e-mail, telefone, links) são preenchidos direto, por correspondência exata. Isso é mais rápido, não gasta chamada de IA e não envia o dado a nenhum provedor sem necessidade. A IA entra no que é ambíguo, e a revisão da pessoa fecha o ciclo.

### Planos e vantagens de cada um

Dá para começar sem cartão de crédito. A IA que lê o currículo e preenche os formulários roda na conta da própria pessoa, no Google (Gemini) ou no Groq, e o LastForm não cobra por esse uso. A assinatura paga o que o LastForm entrega a mais: menos tempo com formulários e uma busca de emprego mais prática.

| | Free | Plus | Pro |
|---|---|---|---|
| Preenchimentos por mês | 10 | Até 500 | Até 1000 |
| Extensão do navegador | Sim | Sim | Sim |
| Leitura do currículo (PDF e DOCX) | Sim | Sim | Sim |
| Revisão de cada campo antes de preencher | Sim | Sim | Sim |
| A IA aprende com as suas respostas e as salva para as próximas candidaturas | Não | Sim | Sim |
| IA | Gemini ou Groq, com a sua chave | Gemini ou Groq, com a sua chave | IA do LastForm, sem precisar cadastrar chave de API |
| Criptografia de ponta para armazenar dados sensíveis com toda segurança | Não | Não | Sim |

O Free preenche com os dados do currículo e não guarda respostas extras. O Plus acrescenta o aprendizado: a IA guarda o que você responde ou corrige e reaproveita quando a mesma pergunta voltar, como "Por que você quer trabalhar aqui?". O Pro acrescenta a IA do LastForm, que usa a chave paga do Gemini e dispensa qualquer configuração, e a criptografia de ponta para armazenar dados sensíveis com toda segurança, liberada só depois de um aceite específico.

Algumas regras valem para todos os planos. Nenhum plano é ilimitado: há também um teto de chamadas de IA por hora e por dia, para conter uso em lote e automação. Quem muda para um plano menor perde os benefícios na hora, mas os dados já salvos continuam guardados (os sensíveis, cifrados) e voltam a valer se a pessoa retornar ao plano. O preço do Plus e do Pro varia por país, seguindo o poder de compra local. Existem pacotes de 3 e 6 meses, cupons de desconto, convites e um programa de indicação.

### Privacidade e segurança

Dados sensíveis, como CPF, RG, endereço e diversidade, só são guardados no plano Pro, cifrados no servidor, e só depois de um aceite específico em Configurações. Quem desliga o consentimento tem os dados apagados na hora. O envio de informações a um provedor de IA também depende de consentimento explícito, que a pessoa pode retirar. O login usa cookie de sessão, a API limita o número de pedidos por IP e o servidor lê o plano da pessoa a cada requisição, sem confiar no que o navegador informa.

### Qualidade e operação

Cada pull request passa por lint, testes unitários, build e testes de ponta a ponta com Playwright. Um teste estrutural trava a organização do código, inclusive um teto de 400 linhas por arquivo. Em produção, as falhas de preenchimento são registradas e agrupadas, o que mostra quais sites e quais tipos de campo mais quebram e dá uma lista real do que corrigir primeiro. A API tem métricas agregadas, um retrato periódico do banco e suporte a OpenTelemetry. O banco usa migrações versionadas, aplicadas antes de cada publicação, e o desligamento do servidor espera os trabalhos em andamento terminarem.

### Cobrança e preços

A cobrança é feita pela Stripe, com checkout hospedado. O preço do Plus e do Pro varia por país, seguindo o poder de compra local, para que o plano faça sentido em qualquer lugar. Há pacotes de 3 e 6 meses, cupons, convites e programa de indicação.

---

# LAST Form

<img src="public/icons/icon128.png" alt="LAST Form" width="64" />

[![CI](https://github.com/jonsuguiyama/last-form/actions/workflows/ci.yml/badge.svg)](https://github.com/jonsuguiyama/last-form/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/jonsuguiyama/last-form/graph/badge.svg)](https://codecov.io/gh/jonsuguiyama/last-form)
[![Version](https://img.shields.io/github/package-json/v/jonsuguiyama/last-form)](https://github.com/jonsuguiyama/last-form/blob/main/package.json)
[![License](https://img.shields.io/github/license/jonsuguiyama/last-form)](https://github.com/jonsuguiyama/last-form/blob/main/LICENSE)

O último formulário de candidatura que você vai precisar preencher!

Extensão Chrome que ajuda a preencher formulários de candidatura a vaga a partir do
seu currículo. É universal (funciona em qualquer site, não só ATS conhecidos como
Gupy/LinkedIn), usando o Gemini (free tier) pra mapear campos e adaptar textos a
limites de caracteres. **Nunca envia uma candidatura sozinho**: sempre mostra um
painel de revisão editável antes de escrever qualquer coisa na página, e o botão
final de "enviar" é sempre seu.

## Como funciona

1. **Perfil**: você sobe seu currículo em PDF na tela de Opções. Um parser local
   (`pdf.js`, sem enviar o binário pra fora) destrincha o PDF, extrai o texto e os
   links, e só então esse conteúdo limpo é mandado pro Gemini, que extrai os dados
   estruturados (experiências, educação, skills...). Você revisa/edita antes de
   salvar, e tudo fica só em `chrome.storage.local`, no seu navegador.
2. **Análise**: em qualquer página de vaga, clique em "Analisar formulário". Um
   content script escaneia os campos do formulário (label, tipo, limite de
   caracteres, obrigatoriedade) e manda pro background, que resolve o que já tem
   salvo localmente (`fieldBindings`/`customQA`) e pede ao Gemini o resto.
3. **Revisão**: um painel é injetado na própria página (Shadow DOM, não conflita com
   o CSS do site) mostrando o valor proposto por campo, editável. Campos onde faltam
   dados no perfil ficam em destaque, e campos obrigatórios bloqueiam o botão de
   preencher até você responder. Se o formulário pedir algo que não está no seu
   currículo, você preenche ali mesmo, e a resposta fica salva pra ser reaproveitada
   em outros formulários no futuro.
4. **Preenchimento**: só depois que você clica em "Preencher formulário" é que os
   valores são escritos na página de verdade. Seções dinâmicas ("+ Adicionar
   experiência") e formulários em várias etapas são tratados automaticamente,
   sempre com o mesmo ciclo de revisão a cada etapa nova.
5. **Envio**: a extensão nunca clica no botão final de candidatura. Isso é sempre
   manual, por design.

Como a ferramenta ainda está em desenvolvimento, ainda existem alguns edge cases
pra trabalhar.

## Estrutura

Ver comentários em cada módulo de `src/lib/`: cada um tem uma responsabilidade
única (scanner de DOM, espera de DOM, motor de preenchimento, navegação de wizard,
seções dinâmicas, cliente do Gemini, schema/matching do perfil).

## Segurança

- Perfil e API key ficam só em `chrome.storage.local` (nunca saem do seu navegador,
  exceto as chamadas que você mesmo aciona pra API do Gemini).
- `.env` é usado só como conveniência em desenvolvimento (pré-preenche o campo de
  API key na tela de Opções) e está no `.gitignore`: nunca é commitado nem vai pro
  bundle de produção.
- A extensão nunca clica no botão final de envio de um formulário: isso é sempre
  uma ação manual sua.
- Campos `type="password"` são ignorados pelo scanner: nunca entram na análise nem
  são mandados pro Gemini, mesmo que já tenham algum valor preenchido na página.
- É basicamente o mesmo modelo de confiança do autocompletar nativo do navegador:
  os dados ficam guardados localmente e só são usados pra preencher campos na
  própria página, sob demanda sua. A diferença é que aqui o preenchimento é
  inteligente (entende o contexto de cada campo em vez de só bater com o nome do
  input) e sempre passa por uma revisão editável antes de ir pra página.

## Próximo passo

Hoje isso roda só como extensão "unpacked" (carregada manualmente via
`chrome://extensions`). O próximo passo seria disponibilizar essa extensão na
Chrome Web Store, o que exige criar uma conta de desenvolvedor e passar pela
revisão do Google. Vou fazer isso assim que tiver uma versão digna e funcionando
de maneira bem satisfatória.

## Contribuindo

Esse projeto é pequeno e ainda em desenvolvimento, mas contribuições são muito
bem-vindas! Se você quiser ajudar, seja com uma correção de bug, uma heurística
nova pra algum tipo de formulário que não é bem detectado, ou até uma ideia de
feature, sinta-se à vontade pra abrir uma issue ou mandar um PR. Antes de mandar
código, rode `npm test` pra garantir que a suíte continua passando.

## License

MIT - see [LICENSE](./LICENSE).
