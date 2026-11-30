> **Este projeto evoluiu para um SaaS.** O LastForm agora vive em um repositório privado. Para saber mais, acesse [lastform.com.br](https://lastform.com.br).

# LAST Form

O último formulário de candidatura que você vai precisar preencher!

Extensão Chrome que ajuda a preencher formulários de candidatura a vaga a partir do
seu currículo. É universal (funciona em qualquer site, não só ATS conhecidos como
Gupy/LinkedIn), usando o Gemini (free tier) pra mapear campos e adaptar textos a
limites de caracteres. **Nunca envia uma candidatura sozinho**: sempre mostra um
painel de revisão editável antes de escrever qualquer coisa na página, e o botão
final de "enviar" é sempre seu.

## O novo LastForm

O LastForm agora é um produto completo, com conta, painel e extensão para o Chrome, em português e inglês. O que mudou desde esta primeira versão:

- **Currículo em PDF ou .docx.** O LastForm organiza sua experiência, formação, habilidades e contatos, e você só revisa.
- **Um clique, formulário preenchido.** A extensão encontra os campos da vaga aberta na tela e preenche tudo.
- **Aprende com você.** Suas respostas e correções melhoram os próximos preenchimentos.
- **Banco de respostas.** Guarda o que você já respondeu, como "Por que você quer trabalhar aqui?", e reaproveita quando a pergunta aparecer de novo.
- **Escolha a sua IA.** Gemini (Google) ou Groq, rodando direto da sua conta.
- **Plano Pro sem chave.** A IA fica por nossa conta, sem configurar nada, e o plano guarda CPF, endereço e outros dados sensíveis com criptografia.
- **Seus dados sob seu controle.** Baixe ou apague tudo quando quiser.
- **Você sempre revisa.** Nada é enviado sem a sua aprovação.

Dá para começar de graça, sem cartão: o plano Free inclui 10 preenchimentos por mês. Os planos Plus e Pro aumentam o limite.

Conheça em [lastform.com.br](https://lastform.com.br).

## Como funcionava a primeira versão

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

## License

MIT - see [LICENSE](./LICENSE).
