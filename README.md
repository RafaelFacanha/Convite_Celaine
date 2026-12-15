# Convite_Celaine

Convite digital de colação de grau em página única (`index.html`), feito para ser aberto no celular e compartilhado pelo WhatsApp. Não precisa de servidor nem de instalação: é HTML, CSS e JavaScript puros.

## Como funciona

- **Painel da formanda:** ao abrir o endereço do site sem nenhum código no link, aparece o painel. Preencha nome do convidado, data, horário, local, endereço e WhatsApp para confirmações.
- **Link personalizado:** os botões do painel geram um link único para cada convidado (enviado pelo WhatsApp, copiado ou aberto em prévia). Os dados do evento ficam salvos no navegador (`localStorage`) para não precisar redigitar a cada convite; o nome do convidado não é salvo.
- **Convite:** quem recebe o link vê o envelope, toca no lacre para abrir, ouve a musiquinha e pode confirmar presença pelo WhatsApp informando quantos acompanhantes vão.
- **Abrir/fechar confirmações:** o arquivo `status.json` controla isso. Com `{"aberto": true}` as confirmações ficam abertas; troque para `{"aberto": false}` e faça commit para encerrar — quem abrir o convite verá "Confirmações encerradas".

## Arquivos

| Arquivo | Para quê |
| --- | --- |
| `index.html` | A página inteira: visual, textos, foto embutida e lógica |
| `status.json` | Liga/desliga as confirmações de presença |

## Privacidade

Os dados do convite (nome do convidado, local, endereço e WhatsApp) viajam codificados no próprio link, em base64 — ou seja, **não são criptografados**. Quem tiver o link consegue ler essas informações, e quem abrir o endereço sem código cai no painel de geração de convites. Compartilhe os links só com os convidados e evite divulgar o endereço base publicamente.

## Publicação

Por ser um site estático, pode ser publicado em qualquer hospedagem de arquivos, como o GitHub Pages (Settings → Pages → branch `main`). Ao testar abrindo o `index.html` direto do computador, o `status.json` pode não carregar; nesse caso o convite considera as confirmações abertas.
