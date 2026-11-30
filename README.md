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
