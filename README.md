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

A primeira versão, descrita mais abaixo, era uma extensão que rodava inteira dentro do navegador: o currículo era lido localmente com pdf.js, o Gemini (plano gratuito) mapeava os campos, e tudo ficava guardado no próprio navegador. Funcionou bem como prova de que a ideia se sustenta. Também deixou claros os limites desse desenho: sem conta, nada acompanha a pessoa entre computadores, não há como saber onde o preenchimento falha, e tudo depende da chave gratuita de quem usa. O novo LastForm nasceu para resolver isso.

### Primeira versão e versão atual

| | Primeira versão (este repositório) | LastForm hoje |
|---|---|---|
| Onde roda | Só no navegador | Extensão, site e servidor próprio |
| Conta | Não existe | E-mail e senha, login com Google, GitHub e LinkedIn |
| Currículo | PDF lido localmente com pdf.js | PDF e DOCX, com revisão da pessoa antes de salvar |
| Dados | Só no navegador | PostgreSQL |
| IA | Gemini gratuito, com a chave da pessoa | Gemini ou Groq com a chave da pessoa, ou a IA do LastForm no plano Pro |
| Respostas novas | Salvas só no navegador | A IA aprende com as suas respostas e as reaproveita nas próximas vagas |
| Dados sensíveis | Não tratados | Criptografia de ponta para armazenar com toda segurança, só no Pro e só com consentimento |
| Falhas | Sem registro | Registro das falhas para corrigir o que realmente quebra |
| Idiomas | Português | Português e inglês |
| Cobrança | Não existe | Planos Free, Plus e Pro, com preço regional |

### Tecnologias

O produto tem três peças que se falam por uma API, todas escritas em TypeScript.

- **Servidor:** Node 24 e Fastify 5, com PostgreSQL acessado pelo Drizzle ORM. O login e a conta usam Better Auth, a cobrança usa Stripe, e a leitura de currículos em DOCX usa `mammoth`. A IA vem do Gemini e do Groq, com modelos de reserva para o caso de um deles falhar. Há também integração com o Emissor Nacional para nota fiscal de serviço.
- **Site:** Next.js 16 (App Router) e React 19, com `next-intl` para português e inglês e Tailwind 4 para o visual. Tem painel da conta, onboarding, revisão do currículo, Ajuda em menu guiado e um painel de administração.
- **Extensão:** Manifest V3, React 19 e Vite com o plugin crxjs. O painel de revisão é desenhado em Shadow DOM, para não herdar o CSS do site da vaga. A extensão lê o formulário aberto na tela, resolve sem IA os campos que já conhece e pede à IA só o que sobra.
- **Infraestrutura:** Railway para o servidor, o site e as rotinas agendadas, Cloudflare na frente e para guardar arquivos temporários, Resend para e-mails, Umami para contar visitas e Docker no ambiente de desenvolvimento. A extensão é distribuída pela Chrome Web Store, para Chrome e Brave.
- **Testes:** Vitest nas três peças, Testing Library na extensão e Playwright para testar o site de ponta a ponta, tudo rodando a cada mudança.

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

Mesmo assim, a IA não é usada onde não precisa. Dados que o sistema já conhece com certeza, como nome, e-mail, telefone e links, são preenchidos direto, por correspondência exata. Isso é mais rápido, não gasta chamada de IA e não envia o dado a nenhum provedor sem necessidade. A IA entra no que é ambíguo, e a revisão da pessoa fecha o ciclo: nada é preenchido sem o clique dela, e a extensão nunca aperta o botão de enviar a candidatura.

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

O Free preenche com os dados do currículo e não guarda respostas extras. O Plus acrescenta o aprendizado: a IA guarda o que você responde ou corrige e reaproveita quando a mesma pergunta voltar, como "Por que você quer trabalhar aqui?". O Pro acrescenta a IA do LastForm, que dispensa qualquer configuração, e a criptografia de ponta para armazenar dados sensíveis com toda segurança, liberada só depois de um aceite específico.

Nenhum plano é ilimitado, e o preço do Plus e do Pro varia por país, seguindo o poder de compra local. Existem pacotes de 3 e 6 meses, cupons de desconto, convites e um programa de indicação.

### Privacidade e qualidade

Dados sensíveis, como CPF, RG, endereço e diversidade, só são guardados no plano Pro e só depois de um aceite específico. O envio de informações a um provedor de IA também depende de consentimento explícito, que a pessoa pode retirar. Na outra ponta, as falhas de preenchimento são registradas e agrupadas, o que mostra quais sites e quais tipos de campo mais quebram e dá uma lista real do que corrigir primeiro.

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
