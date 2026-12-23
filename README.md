# Página do Funil Avaliação

Diagnóstico de 11 perguntas em `genosgroup.com.br/avaliacao`.

> **Desde 22/12/2026 a página é a avaliação das pontas**, que pergunta qual ponta do
> negócio está mais solta — marketing, vendas ou gestão — e serve a qualquer negócio,
> com ou sem equipe.
>
> A avaliação anterior (*Orçamento Parado*, de clínica, com a bifurcação clínica
> × serviço/comércio) foi **descontinuada**. Ela está guardada como backup em
> [`docs/arquivo/avaliacao-orcamento-parado.html`](docs/arquivo/avaliacao-orcamento-parado.html),
> **fora da pasta `public/`, portanto não servida**. Boa parte deste README ainda
> descreve aquela página: o que vale para as duas é a regra do prefixo, o deploy e a
> medição.

## A avaliação das pontas

Onze perguntas de múltipla escolha. O resultado aponta a ponta mais solta, estima
quantas pessoas chamam e não compram por mês, quanto isso poderia valer, e entrega um
plano para a semana — um plano diferente para quem trabalha sozinho e para quem já tem
equipe.

O lead cai na aba **`Pontas`** da planilha `[Funil AVALIAÇÃO] Leads`, própria, porque as
perguntas são outras. Ver `apps-script/leads.gs`, no bloco da avaliação das pontas.

Arquivos que a página usa, e que por isso **não podem ser apagados**:

| Arquivo | Para quê |
| --- | --- |
| `public/avaliacao-pontas-og.png` | a prévia do link ao compartilhar (1200×630) |
| `public/avaliacao-guia-vendas-perdidas-whatsapp.pdf` | o guia que aparece quando a ponta é vendas |

`public/avaliacao-og.png` é da avaliação antiga e já não é usado por nenhuma página.
Fica por enquanto, para não quebrar a prévia de link antigo que ainda circule.

**URL no ar:** `https://genosgroup.com.br/avaliacao`
**Hospedagem:** Cloudflare Workers (assets estáticos), com deploy automático a partir deste repositório.

O link curto `genosgroup.com.br/dinheiroparado` continua valendo e não precisou de
ajuste: ele aponta para o caminho `/avaliacao`, que não mudou. Só o conteúdo da página
mudou. A UTM dele segue `utm_campaign=avaliacao`.

> **O endereço é `genosgroup.com.br/avaliacao`,** confirmado pelo Genos em 01/10/2026.
> O `clinicas.` saiu porque a ferramenta agora atende clínica E não-clínica; o
> posicionamento de clínica continua no conteúdo e na venda, não na URL.
>
> `clinicas.genosgroup.com.br/avaliacao` **saiu do ar em 01/10/2026**, por decisão do
> Genos: a rota foi removida no painel, sem redirect, porque o link antigo já não
> circulava em lugar nenhum. O `docs/README-original.md` e a tarefa do ClickUp pedem
> `/orcamento-parado`: é da versão antiga e não vale mais.

---

## O que tem aqui

| Caminho | O que é |
| --- | --- |
| `public/index.html` | A página. HTML único, sem build, sem CDN, sem framework. Abre com duplo clique e funciona offline. É a única pasta que vai ao ar. |
| `wrangler.jsonc` | Configuração do Worker que serve a página. |
| `apps-script/leads.gs` | Código do Google Apps Script que grava os leads na planilha (24 colunas). |
| `ferramentas/gerador-de-links.html` | Ferramenta interna para montar links com UTM sem errar a grafia. **Não publicar junto com a página.** |
| `docs/README-original.md` | README que veio no `funil-avaliacao-v3.zip`, preservado. Traz o racional completo do cálculo. |
| `docs/PADRAO-MEDICAO.md` | **O padrão de medição para LPs da Genos e de clientes.** Roteiro em ordem de execução, mais o porquê de cada decisão. Nasceu desta página e vale para as próximas. Leia antes de ativar qualquer LP nova. |
| `j.png` | Marca da Genos. É a origem do favicon, que está embutido no HTML em base64 para a página seguir sendo um arquivo único. |

---

## Estado atual: no ar e gravando

Nada aqui está pendente. A página responde, o Apps Script está publicado, e o lead
cai na planilha. Esta seção existe para quem precisar refazer o caminho.

- `CONFIG.WEBHOOK` **está preenchido** no `public/index.html` com a URL do `/exec`.
- A aba `Leads` já está com as 24 colunas da v3.
- O Worker `funil-avaliacao` está implantado, com a rota `genosgroup.com.br/avaliacao*`.

> Toda vez que substituir o `public/index.html` por uma versão nova vinda do Drive,
> confira estas quatro coisas, que moram dentro do próprio HTML e se perdem na troca:
> **1.** `CONFIG.WEBHOOK` com a URL do `/exec`;
> **2.** `<title>Avaliação</title>` e o `<link rel="icon">` em base64;
> **3.** a trava `avancando` em `escolher()`;
> **4.** a rede de segurança `faltando` em `revelar()`.
> As duas últimas estão explicadas em *Correções aplicadas sobre o material original*.

---

## Como publicar

O deploy é automático: **todo push nesta branch republica o Worker**. Não há build —
o Cloudflare só copia o conteúdo de `public/`.

Só o que está em `public/` vai ao ar. As pastas `apps-script/`, `ferramentas/` e
`docs/` são de uso interno e ficam fora, porque o Worker serve exclusivamente
o diretório declarado em `wrangler.jsonc`.

### Como o deploy acontece

`.github/workflows/deploy.yml` roda `wrangler deploy` no runner do GitHub a cada push
que toque `public/` ou `wrangler.jsonc`. Mudança só de documentação não republica.

Depende de um segredo no repositório: **`CLOUDFLARE_API_TOKEN`**, em
*Settings › Secrets and variables › Actions*. O token precisa da permissão
**Account › Workers Scripts › Edit**. O Account ID está no próprio workflow — não é
segredo, é o mesmo que aparece na URL do painel.

A versão do Wrangler está **fixada** no workflow. Não solte essa versão: o Wrangler 3
não sabe publicar um Worker que só serve assets e falha com `Missing entry-point`.

### Onde a implantação responde

O Worker se chama `funil-avaliacao` e responde sempre em:

```
https://funil-avaliacao.group-656.workers.dev
```

Esse endereço serve para conferir uma implantação antes de mexer na rota, e continua
respondendo depois — é o mesmo conteúdo, sem passar pelo domínio.

### A rota

A rota fica no painel (**Worker › Settings › Domains & Routes**), não no
`wrangler.jsonc`, para que uma mudança de zona ou de permissão não quebre o deploy.

Rota em uso:

```
genosgroup.com.br/avaliacao*   ← o endereço oficial, e o único

A rota clinicas.genosgroup.com.br/avaliacao* foi removida em 01/10/2026.
```

### Todo arquivo servido tem que começar com `avaliacao`

A rota casa por **prefixo**. Um arquivo em `/og.png` nunca chega a este Worker: cai no
site principal e dá 404. Por isso a imagem de prévia e o guia se chamam
`avaliacao-og.png` e `avaliacao-guia-*.pdf`.

Isso esteve quebrado por três semanas sem ninguém ver, porque o teste servia o
`public/` direto e provava que o arquivo **existe** — não que ele é **alcançável pela
rota**. Hoje o servidor de teste simula a rota e devolve 404 fora do prefixo, então o
erro volta a aparecer onde deve.

**O asterisco não é enfeite.** A rota casa contra a URL inteira, query string
incluída, então `/avaliacao` sem asterisco deixaria de fora exatamente os links de
anúncio, que sempre chegam com `?utm_source=...`.

Esse hostname também é servido pelo Worker `lp-genos-exclusivo-clinicas`. Os dois
convivem: a Cloudflare escolhe a rota mais específica, então `/avaliacao*` vem para cá
e todo o resto continua na landing page. **Não use uma rota `/*` neste Worker** — ela
empataria em especificidade com a da landing e o resultado passaria a depender de
ordem, não de regra.

Como `not_found_handling` está em `single-page-application`, qualquer caminho servido
por este Worker devolve a página. Isso é proposital: a URL vai para anúncio, bio e
prospecção, e um caractere a mais no fim do link não pode virar 404.

### A conversão dispara antes da confirmação da planilha, e isso é sabido

O padrão da Genos (`AGENTS.md` §1.7) pede `generate_lead` e `Lead` **depois** da
resposta de sucesso da API. Esta página dispara antes:

```js
enviar();                 // fetch sem esperar resposta, com .catch(()=>{})
evento('generate_lead');
meta('Lead');
```

**O risco:** se o endpoint cair, o lead não chega na planilha mas GA4 e Meta contam a
conversão assim mesmo. Painel saudável, planilha vazia — e a Meta otimizando em cima de
evento que não virou lead.

**Por que fica assim mesmo**, decidido em 22/12/2026: a correção óbvia é disparar dentro
do `.then()`, ou somar um evento `envio_falhou`. Só que o Apps Script responde com
redirect para `script.googleusercontent.com`, e se o CORS falhar no navegador o `fetch`
rejeita **mesmo com o lead gravado**. O alarme dispararia sozinho. Verificar isso exige
um navegador de verdade, que a sessão de nuvem não tem.

**O contrapeso que existe hoje:** manda-e-esquece nunca perde conversão por aba fechada
cedo, e o n8n avisa a cada lead que entra — silêncio prolongado no WhatsApp é sinal.

**Como conferir à mão**, de vez em quando: compare a contagem de `generate_lead` no GA4
com o número de linhas da aba `Pontas` no mesmo período. Divergiu muito, o envio está
falhando calado. Aí vale pagar o custo de testar a correção num navegador.

### Os links curtos das bios

Na bio aparece só o caminho curto. As UTMs ficam no destino da regra, no painel, e
quem clica nunca as vê — chega na página já etiquetado. São Redirect Rules em
**genosgroup.com.br › Regras › Visão geral**, e **não passam por este Worker**.

| Na bio | Perfil | Vai para |
| --- | --- | --- |
| `/comeceaqui` | Instagram da Thalita | `/avaliacao` com `utm_source=instagram_thalita` |
| `/bio` | Instagram da Genos | `/avaliacao` com `utm_source=instagram_genos` |
| `/dinheiroparado` | antigo, da bio da Thalita | o mesmo que `/comeceaqui` |

As três foram criadas/ajustadas pela API em 22/12/2026, na zona
`6a0dab524e44d0b044cb6a01aba7dd8d`, ruleset `18b3e5f411144b0c817561e0e40ab413`
(fase `http_request_dynamic_redirect`). Conferidas no ar: com e sem barra no fim, e com
`?fbclid=` no fim, que é descartado.

Os dois novos são **302 e não 301**, de propósito. O 301 é "mudança permanente" e o
navegador memoriza o destino: é por isso que quem clicou no `/dinheiroparado` antes de
22/12/2026 pode continuar indo para a avaliação antiga por um tempo. Com 302, o destino
pode ser repointado numa troca de oferta sem esse efeito — que é justamente o que se
espera de um link fixo de bio.

Por isso também o nome é do **perfil**, não da oferta: `/comeceaqui` e `/bio` continuam
valendo quando a avaliação mudar de novo, bastando trocar o destino no painel. O
`/dinheiroparado` é o contraexemplo: o nome fala da oferta de 2026 e a página já não
fala disso.

As três apontam para `utm_campaign=pontas`. Se uma ficar para trás, o mesmo tráfego se
divide em duas campanhas no GA4 e os números param de somar.

#### Mexer nessas regras pela API, sem abrir o painel

As três foram criadas assim em 22/12/2026, pelo conector da Cloudflare. Os escopos
**mínimos** para ler e escrever Redirect Rules, conforme o `x-api-token-group` do spec:

```
Zone Zone Read                 achar a zona pelo nome
Dynamic URL Redirects Write    ler e escrever as Redirect Rules
```

Só esses dois. Na tela de autorização da Cloudflare, em *Advanced › Edit base scopes*.
Conceder `Full access` funciona, mas entrega a conta inteira — DNS incluso — e não há
motivo: a tarefa cabe nesses dois.

Duas armadilhas que custaram tentativas:

- **`PATCH` de uma regra exige a regra inteira**, não só o campo que muda. Mandar só
  `action_parameters` devolve `action is required`; mandar `action` junto devolve
  `expression cannot be blank`. Leia a regra, troque o que precisa, reenvie tudo.
- **`curl -L` num `POST` para o Apps Script vira `GET`** e devolve 405. O `/exec`
  responde 302 para `script.googleusercontent.com`. O script **executa assim mesmo**,
  então cada tentativa grava uma linha, mesmo quando o `curl` não lê a resposta.

### A regra antiga: `/dinheiroparado`

`genosgroup.com.br/dinheiroparado` é o link da bio do Instagram da Thalita. Ele **não
passa por este Worker**: é uma Redirect Rule no painel (**genosgroup.com.br › Regras ›
Visão geral**, regra `dinheiroparado (bio Thalita)`), criada em 15/10/2026. Responde
301 para:

```
https://genosgroup.com.br/avaliacao?utm_source=instagram_thalita&utm_medium=social&utm_campaign=avaliacao&utm_content=bio
```

A expressão da regra casa só esse caminho, com ou sem barra no fim, e só neste host:

```
(http.host eq "genosgroup.com.br" and http.request.uri.path in {"/dinheiroparado" "/dinheiroparado/"})
```

**Preservar string de consulta fica desmarcado.** O Instagram acrescenta coisas no fim
do link (`?fbclid=...`); desmarcado, isso é descartado e as UTMs chegam exatamente como
estão acima.

**A regra guarda o link inteiro e não acompanha o deploy.** Se mudar o caminho
`/avaliacao` ou qualquer UTM, o destino em *Então…* tem que mudar junto, à mão. E como
é 301, o navegador de quem já clicou memoriza o destino antigo e pode continuar indo
para ele por um tempo.

`utm_medium` é `social` por decisão da tarefa (o GA4 não reconhece `bio` como meio).
Isso difere do que o `ferramentas/gerador-de-links.html` sugere para a bio
(`instagram` · `bio` · `perfil-thalita`).

---

## O Apps Script

Planilha de destino: [**[Funil AVALIAÇÃO] Leads**](https://docs.google.com/spreadsheets/d/1THyTEurgi6jYSL110C9FSwK6pse1psTCxnlz_yOyKYQ/edit)

Já está instalado e publicado. **Não crie uma implantação nova sem necessidade:**
isso gera uma URL diferente, e a URL antiga é a que está dentro do HTML. A gravação
de leads para sem dar aviso nenhum.

Alterou o código? Salvar não basta para o endpoint. Vá em
**Implantar › Gerenciar implantações**, edite a existente e troque a Versão para
"Nova versão". Assim a URL continua a mesma.

Para conferir se está no ar, abra a URL do `/exec` no navegador:

```json
{"ok":true,"msg":"Endpoint do Orçamento Parado v3 no ar."}
```

Instalar do zero, em outra planilha, está descrito no cabeçalho do próprio
`apps-script/leads.gs`.

### Fuso horário

A coluna `Data` é gravada no fuso da **planilha**, não no do script. Planilha nova do
Google nasce em horário do Pacífico, e o lead chega 4 horas atrasado sem ninguém
perceber até comparar com o relógio.

O script corrige isso sozinho (`garantirFuso`, fixado em `America/Sao_Paulo`). Se a
conta não tiver permissão para alterar o fuso pelo código, ele segue gravando e deixa
um aviso no log em vez de falhar — nesse caso o ajuste manual em
**Arquivo › Configurações › Fuso horário** é obrigatório.

Linhas gravadas antes do ajuste não são corrigidas retroativamente: o valor já foi
armazenado traduzido.

---

## A bifurcação na entrada

A primeira tela não diz "clínica". A primeira pergunta é **"Que tipo de negócio você
tem?"**, e ela decide o caminho:

| Resposta | Para onde vai |
| --- | --- |
| Saúde ou estética | as 11 perguntas de sempre, resultado completo, lead na aba `Leads` |
| Serviço ou comércio | **calculadora geral de 5 perguntas**, número próprio, guia em PDF depois, registro na aba `Outros negócios` |

**Os dois caminhos entregam número.** A tela 1 promete "o número aparece" para todo
mundo; se só a clínica chegasse num número, a promessa quebraria no meio. Por isso o
guia deixou de ser o destino do não-clínica e virou **segundo contato**, oferecido
depois do número.

**Por que o filtro fica aqui e não na entrada.** No tráfego pago se filtra na porta,
porque cada impressão é paga. No orgânico é o contrário: a impressão é de graça e quem
clica sem perfil não custa nada. Os reels falam com dono de negócio em geral de
propósito, porque é disso que depende o alcance — então o filtro desce para o ponto mais
tardio possível, que é aqui dentro.

E o vocabulário de clínica, que é o que torna o diagnóstico convincente, continua
inteiro. Ele só aparece **depois** que a pessoa se identificou, nunca antes.

**O braço "outro" não é lead.** Não dispara `generate_lead` nem o `Lead` da Meta, e não
entra na aba `Leads`. Contar como lead sujaria a taxa de conversão e faria a campanha
otimizar por quem não queremos. Ele serve para uma coisa só: medir quanto do orgânico
chega fora do perfil.

**A tela de tipo fica fora do array `PERGUNTAS`**, de propósito. Assim o fluxo de clínica
não muda em nada e o contador segue honesto em "01 de 11".

### A calculadora geral

Cinco perguntas, mesma maquinaria de tela do fluxo de clínica — `renderPergunta`,
`escolher` e `avancar` são as mesmas funções, com `FLUXO` apontando para outro array.
Duplicar a maquinaria teria criado duas coisas para manter e uma para esquecer.

O gate também é o mesmo: a copy é idêntica, só o rótulo troca para "Instagram do
negócio", porque "Instagram da clínica" não serve para uma padaria.

```
nao_fecharam     = contatos_mes * (1 - taxa_fecho)
somem_sem_retoma = nao_fecharam * taxa_vazamento
parado_mes       = somem_sem_retoma * REC_MES  * ticket   ← o número grande
parado_base      = base_parada     * REC_BASE  * ticket   ← o contexto
```

`REC_MES` (0,20) e `REC_BASE` (0,02) são **as duas premissas da página inteira**, e as
únicas que não saem da boca do dono. São conservadoras de propósito e estão escritas na
tela, no acordeão: o número precisa ser conferível na mão, não impressionar. São também
o ponto de calibração se os testes mostrarem exagero.

**O arredondamento é sempre para baixo.** R$ 7.350 vira "R$ 7 mil". Abaixo de mil mostra
o valor cheio truncado: cortar na centena transformava R$ 54 em "R$ 0", que parece erro
da página e não resposta.

**Este caminho não é lead comercial.** Não dispara `generate_lead` nem o `Lead` da Meta.
O posicionamento de venda segue sendo clínica — mudou a ferramenta, não o discurso.
O evento próprio é `geral_capturado`, e ele carrega a **faixa** do número, que é o que
permite calibrar as constantes sem olhar lead a lead.

### O guia

`CONFIG.GUIA` aponta para `public/guia-vendas-perdidas-whatsapp.pdf`, servido pelo
próprio Worker. **Não use link do Drive:** pede permissão, abre visualizador em vez de
baixar, e quebra quando alguém mexe na pasta.

Com `CONFIG.GUIA` vazio o botão de download não aparece e a tela promete o envio por
WhatsApp — em vez de oferecer um arquivo que daria 404.

---

## O gate pede @ do Instagram e WhatsApp

Não pede nome. A decisão é de 09/09: o @ identifica a clínica e ainda deixa olhar a
operação antes da conversa, coisa que um primeiro nome não faz. Trocar em vez de somar
mantém o gate em dois campos, que é o que menos atrapalha a conversão no ponto exato
em que a pessoa decide se continua.

**Os dois campos travam o botão.** Sem @ válido ou sem WhatsApp, "Ver meu número" não
avança. Foi uma escolha consciente: o @ vale mais preenchido do que a fração de leads
que desiste por causa dele. Se um dia isso se mostrar caro, a trava do @ sai de
`validar()` sozinha, sem tocar em mais nada.

**`lerInstagram()` é tolerante na entrada e rígido na saída.** Aceita `@clinica`,
`clinica`, `instagram.com/clinica` e a URL inteira com `?igshid=...`, e sempre grava
`@clinica`. Sem isso a planilha receberia o mesmo perfil escrito de cinco jeitos e
nenhum filtro funcionaria.

**A coluna `Nome` da planilha continua existindo e passa a ficar vazia.** É de
propósito: removê-la obrigaria a migrar a planilha de novo, e ela não atrapalha nada
parada ali. As linhas antigas seguem com o nome que já tinham. Se um dia a coluna for
removida, tire-a do `CABECALHO` **e** do `appendRow`, na mesma posição.

O @ também substituiu o nome em dois lugares de tela: o rótulo do resultado
("Seu resultado, @clinica") e a mensagem pronta do WhatsApp ("Oi! Sou da @clinica...").
Na mensagem a perda é pequena, porque o WhatsApp já mostra o nome do perfil de quem
escreve — e saber a clínica ajuda mais do que saber o primeiro nome.

---

## Três detalhes técnicos que não devem ser mexidos

**1. `Content-Type: text/plain` é de propósito.** Com `application/json`, o navegador
dispara um preflight CORS que o Google Apps Script não responde, e o lead se perde
em silêncio. Se parecer errado, é intencional.

**2. São até dois envios por lead.** O primeiro acontece no gate, com tudo, o
Instagram incluído. O segundo acontece se o lead responder a pergunta do sistema de
gestão na tela de resultado, e vem com `atualizacao: true`. O script procura a linha
do mesmo WhatsApp nas últimas 50 e completa a coluna, em vez de duplicar.

**3. A aba `Outros negócios` é independente.** O `doPost` desvia para ela **antes** de
tocar em qualquer coisa do fluxo de clínica, e ela se cria sozinha na primeira gravação.
Se um dia a aba `Leads` mudar de formato, esta não é afetada.

**4. A gravação na planilha é por posição.** `CABECALHO` e o `appendRow` do
`doPost` são duas listas paralelas. Mexeu em uma, mexa na outra, no mesmo índice.

---

## Google Analytics

Ligado, em `CONFIG.GA_ID` no `public/index.html`:

```js
GA_ID: 'G-X2G6KW4TNY'
```

É o fluxo de web `genosgroup.com.br`, da propriedade `445075916`. **Deixar esse campo
vazio desliga o Analytics por completo** — a página volta a não carregar nada de fora
e a abrir offline, como ela nasceu.

Onde achar o ID de novo, se precisar: *Administrador › Coleta e modificação de dados ›
Fluxos de dados › (o fluxo da web)*. É o campo "ID de medição", que o GA às vezes
mostra traduzido como "ID DA MÉTRICA". Não confundir com o ID da propriedade, que é
só numérico, nem com um ID do Tag Manager, que começa com `GTM-`.

> O que precisa ficar configurado **no painel do GA4** — dimensões personalizadas,
> principais eventos, retenção e filtro de tráfego interno — está em
> [`docs/PADRAO-MEDICAO.md`](docs/PADRAO-MEDICAO.md), seção 3. Nada disso dá para
> fazer por código, e sem isso metade do que a página manda não aparece no relatório.

### A página divide o fluxo com o site principal

O fluxo é de `genosgroup.com.br` e a página vive em `genosgroup.com.br/avaliacao`, no
mesmo domínio. A consequência é que **os dados da página entram misturados com os do
site principal** — agora nem o nome do host os separa, já que é o mesmo.

Para separar, a página se marca sozinha. O `gtag('config', ...)` manda um
**grupo de conteúdo**:

```js
gtag('config', CONFIG.GA_ID, {content_group: 'Avaliação · Orçamento Parado'});
```

`content_group` é dimensão **nativa** do GA4: aparece nos relatórios sem precisar
registrar dimensão personalizada e sem tocar em nada no painel.

Três formas de ver a página isolada, da mais rápida para a mais permanente:

1. **Comparação** (o botão *Adicionar comparação*, no topo de qualquer relatório):
   `Grupo de conteúdo` **exatamente igual a** `Avaliação · Orçamento Parado`. Vale para
   o relatório inteiro e é o caminho de menos cliques.
2. **Filtro por caminho:** `Caminho da página` começando com `/avaliacao`. Serve quando
   quiser conferir sem depender da marcação. Filtrar por `Nome do host` não serve mais
   para isolar: desde que a página mudou para o apex, o host é o mesmo do site todo.
3. **Nenhum filtro:** os oito eventos abaixo só existem nesta página. Qualquer
   relatório montado em cima deles já nasce isolado.

Fluxo separado só faria sentido para separar acesso ou cobrança, e o custo é perder a
jornada de quem vê a página e depois navega para o site principal.

### Os eventos

Os oito cobrem o funil inteiro, na ordem em que acontecem:

| Evento | Quando dispara | O que leva junto |
| --- | --- | --- |
| `diagnostico_iniciado` | clicou em "Fazer a conta da minha clínica" | — |
| `pergunta_respondida` | a cada resposta, 11 por lead completo | `pergunta`, `ordem`, `resposta` |
| `gate_visto` | terminou as 11 e chegou no gate | — |
| `generate_lead` | passou do gate, com @ e WhatsApp válidos | — |
| `lead_capturado` | idem, no mesmo instante | `saida`, `gargalo`, `diagnostico` |
| `resultado_visto` | o número apareceu na tela | — |
| `sistema_respondido` | respondeu a pergunta pós-gate | `sistema` |
| `whatsapp_clicado` | clicou no botão final | `saida`, `gargalo` |

`generate_lead` é nome padrão do GA4, então entra nos relatórios de conversão sem
configuração extra. `lead_capturado` dispara junto e carrega o recorte que o padrão
não leva.

**O `ordem` do `pergunta_respondida` é o que vale mais aqui.** É ele que responde em
qual das 11 perguntas as pessoas desistem, que é a única forma de saber se o
formulário está longo demais sem ficar no chute.

### Duas coisas a saber

**Métrica não pode quebrar tela.** Todo disparo passa por `evento()`, que engole
qualquer erro. Com o Analytics desligado, ou com o script do Google barrado por
bloqueador de anúncio, vira no-op. Isso é de propósito: esta página já perdeu lead
por um erro de JavaScript que ninguém viu.

**O Analytics é a única coisa externa na página.** Sem `GA_ID` ela segue sendo um
arquivo único sem dependência nenhuma. Com ele, passa a carregar o `gtag.js` do
Google — e é bom saber disso antes de prometer que a página funciona offline.

---

## UTMs

São capturados automaticamente da query string e vão para a planilha, nas colunas
`Canal`, `Formato`, `Campanha` e `Variação`. Basta usar links com
`?utm_source=...&utm_medium=...&utm_campaign=...&utm_content=...`.

Para montar esses links sem errar a grafia, use `ferramentas/gerador-de-links.html`,
que já normaliza acento, maiúscula e espaço.

---

## O que mudou da v2 para a v3

| | v2 | v3 |
| --- | --- | --- |
| Perguntas | 12, mais 1 depois do gate | 11, mais 1 depois do gate |
| Orçamentos parados | era uma pergunta | saiu, e não volta |
| Ordem | funil inteiro em sequência | porte, depois quem atende, depois o funil |
| Número em destaque | anual | **mensal** |
| Aproveitamento | índice 0 a 100 com pesos inventados | quantos de cada 100 viram paciente |
| Referências 52 e 78 | chutadas, apareciam na tela | **saíram** |
| Blocos de apoio | tudo em reais | os frágeis só em pessoas |
| Classificação de saída | caixa, via ticket e potencial | 3 critérios juntos: cadeiras ≥ 2, ticket ≥ R$ 3 mil, contatos ≥ 81 |
| Colunas na planilha | 41 | **24**, só respostas e leitura |
| WhatsApp de destino | 5521975613690 | **5521985237650** |

**Por que a pergunta de orçamentos parados saiu.** Era a que mais exigia consultar o
sistema, e convidava o dono a se defender: ele acha que faz follow-up, então
responderia "limpamos sempre" mesmo tendo pilha parada.

**Por que o número principal virou mensal.** O anual multiplicava tudo por doze e
transformava a conta num número que ninguém acredita. O valor de 12 meses continua
na página, mas mais abaixo e explicado como repetição do mesmo mês.

**A ordem das perguntas não é negociável.** O funil (agendamento, comparecimento,
conversão) vem depois de três perguntas sobre quem atende. O dono primeiro conta que
o processo é frágil e só então responde as taxas: o resultado ruim deixa de ser
surpresa e vira consequência do que ele mesmo acabou de descrever.

O racional completo do cálculo — a mesma régua nas três etapas, a regra dos três
"não sei", o aproveitamento, o segundo eixo e a classificação de saída — está em
`docs/README-original.md`.

---

## Correções aplicadas sobre o material original

Duas, ambas no `public/index.html`, e **precisam ser reaplicadas** a cada versão nova
que vier do Drive, porque o arquivo original não as tem.

**1. A trava `avancando`, em `escolher()`.** Sem ela, dois toques dentro da animação
de 240 ms agendavam dois avanços e a pergunta seguinte era pulada sem resposta. Doze
perguntas depois, `calcular()` estourava em `Cannot read properties of undefined`, o
botão do gate não fazia nada, e o `.catch(()=>{})` do envio garantia que ninguém
ficasse sabendo. Isso aconteceu em produção.

**2. A rede de segurança `faltando`, em `revelar()`.** Se por qualquer motivo faltar
uma resposta, leva o lead de volta àquela pergunta em vez de estourar no cálculo.

> Ao testar isso automaticamente, **clique rápido e mais de uma vez**. Um teste que
> espera 400 ms entre cliques passa por cima do bug sem vê-lo.

---

## Checagem antes de publicar

- [ ] `CONFIG.WEBHOOK` preenchido com a URL do `/exec`
- [ ] Título da aba e favicon no lugar
- [ ] Trava `avancando` e rede `faltando` presentes
- [ ] Fluxo inteiro preenchido, e a linha apareceu na planilha com as 24 colunas
- [ ] Fluxo preenchido **com cliques repetidos**, conferindo que nenhuma pergunta é pulada
- [ ] Teste com três "não sei", conferindo que o gargalo vira "Não se mede" e o aproveitamento some
- [ ] A pergunta do sistema, pós-gate, respondida, conferindo que **completou a linha em vez de criar outra**
- [ ] Gate testado vazio, conferindo que ele **não deixa passar** sem o @ e sem o WhatsApp
- [ ] Gate testado com `instagram.com/clinica`, conferindo que a planilha grava `@clinica`
- [ ] Botão final abre o WhatsApp com a mensagem já escrita
- [ ] Testado no celular, que é onde o dentista vai responder

---

## Manutenção da página

- **Perguntas e faixas:** array `PERGUNTAS`. Cada opção tem `t` (texto exibido) e `v` (valor usado na conta).
- **Taxas do cálculo:** função `calcular()`. Se mudar taxa, mude também o texto do
  acordeão "Como essa conta é feita", senão a página passa a mentir sobre a própria conta.
- **Referências de mercado:** constante `REF`.
- **Sistemas de gestão oferecidos:** constante `SISTEMAS`.

> O `docs/README-original.md` cita uma constante `TETO`. Ela era da v2 e não existe
> mais: a v3 trocou o índice normalizado pela multiplicação direta das três taxas.

---

## Pendências conhecidas (herdadas do material original)

1. **A pergunta da base mistura dois públicos.** Ela pede "pacientes antigos e
   interessados que nunca fecharam, tudo somado", e os dois reativam em ritmos
   incomparáveis. Separar em duas perguntas é a melhoria mais valiosa para a próxima versão.
2. **A régua de pós-conversão não existe.** Hoje o lead cai na planilha e depende de
   alguém olhar. O previsto é mensagem automática em 2 minutos e contato humano em até 1 hora.
3. **A Saída 2 ainda não tem destino próprio.** Todos vão para o mesmo WhatsApp por
   enquanto, e a separação vive na coluna `SAÍDA` da planilha. Quando a página da
   Intervenção existir, trocar o botão.
4. **Não há colunas de CRM na planilha.** A v2 tinha `ID Kommo` e `Status sincronização`
   vazias; a v3 as removeu. O `docs/README-original.md` ainda as menciona — está
   desatualizado nesse ponto. Quando o fluxo para o Kommo for montado, acrescente as
   colunas no fim do `CABECALHO` **e** na mesma posição dentro do `appendRow`.
