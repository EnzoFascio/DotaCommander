# Dota Commander

Card game de comandantes inspirado no Commander do Magic, com o universo de Dota 2: heróis comandantes, lanes, last hits, selva, runas, itens com receitas e o duelo contra o Roshan. Todos contra todos, de 2 a 4 jogadores. Dá para jogar contra bots ou online com amigos.

As regras completas estão no próprio jogo, na aba **Manual**. Ela também fica disponível no botão "Manual" durante a partida.

## Rodar no seu computador

```bash
npm install
npm run dev        # http://localhost:5173
```

Comandos úteis:

| Comando | O que faz |
|---|---|
| `npm run dev` | Jogo em modo desenvolvimento (recarrega sozinho ao editar). |
| `npm run build` | Confere os tipos e gera o site estático em `dist/`. |
| `npm run preview` | Serve o `dist/` localmente, para testar o build. |
| `npm run sim -- 20 4` | Simula 20 partidas de 4 bots e mostra estatísticas de balanceamento. |

## Jogar online com amigos (sem servidor, de graça)

As salas são **P2P**. Quem cria a sala hospeda a partida no próprio navegador, e os amigos se conectam direto a ele pelo código ou pelo link de convite. Para os navegadores se encontrarem, o jogo usa o serviço público e gratuito do [PeerJS](https://peerjs.com/). A partida em si vai direto entre os jogadores.

1. Gere o site com `npm run build`.
2. Publique a pasta `dist/` em qualquer hospedagem estática gratuita:
   - **Netlify Drop**: arraste a pasta `dist/` em https://app.netlify.com/drop.
   - **GitHub Pages**, **Cloudflare Pages** ou **Vercel** também funcionam. O build usa caminhos relativos, então roda até em subpasta.
3. Abra o site e vá em **Jogar → Online → Criar sala**. Mande o link de convite para os amigos.

Para jogar na mesma rede (Wi-Fi de casa), rode `npm run dev -- --host` e mande para o amigo o endereço de rede que o Vite mostra, por exemplo `http://192.168.x.x:5173`. Sem o `--host`, o servidor de desenvolvimento só aceita conexões deste computador, que é o mais seguro no dia a dia.

Como funciona a sala:
- **O anfitrião precisa manter a aba aberta.** Se ele recarregar a página, a sala volta no mesmo ponto e os amigos reconectam sozinhos. Se ele sair, a sala acaba.
- Quem cair reconecta automaticamente. Se ficar mais de 45 s fora durante a partida, um bot joga por ele até a volta.
- O anfitrião pode preencher lugares vazios com bots.
- Cada jogador recebe só o que pode ver: a mão e o deck dos outros ficam ocultos.

### Servidor dedicado (opcional, para o futuro)

Para ter salas que não dependam do anfitrião, existe um servidor Node pronto, que roda a mesma lógica de sala:

```bash
npm run online     # compila no modo servidor e sobe tudo em http://localhost:8787
```

Em desenvolvimento, rode `npm run server` junto com `VITE_NET=server npm run dev`.

## Arte e som

- **Arte oficial do Dota 2:** heróis, habilidades (táticas/reações) e itens usam as imagens do CDN público do Dota 2, carregadas da internet. Creeps, mobs da selva, invocações, courier e Roshan usam os renders dos modelos do jogo, salvos em `public/art/units/` (creeps de rota e courier têm versão Iluminada e Temida). É um projeto de fã, para uso pessoal e sem fins comerciais. Sem internet, as imagens do CDN são trocadas por ícones desenhados. Os mapeamentos ficam em `src/ui/dotaArt.ts`.
- **Sons:** sintetizados na hora pelo navegador (`src/ui/sfx.ts`), sem arquivos de áudio. Há um botão de som no menu e na partida.

## Onde mexer

| Quero mudar… | Arquivo |
|---|---|
| Números de balanceamento (vida, ouro, Roshan, torres…) | `src/game/config.ts` |
| Heróis (habilidades, atributos, build de itens, skins) | `src/data/heroes/*.ts` |
| Cartas | `src/data/cards/` (`neutral`, `strength`, `agility`, `intelligence`, `signature`) |
| Itens e receitas | `src/data/items.ts` |
| Decks prontos e decks especiais de skin | `src/data/decks.ts` |
| Monstros da selva, creeps e Roshan | `src/data/creatures.ts` |
| Runas | `src/data/runes.ts` |
| Espécies | `src/data/species.ts` |
| Palavras-chave e status (textos do manual e das dicas) | `src/game/keywords.ts` |
| Regras do motor (combate, turno, Roshan) | `src/game/engine/` |
| Inteligência dos bots | `src/game/ai/ai.ts` |
| Salas online | `src/net/` (`room.ts` = lógica da sala, `p2p.ts` = WebRTC, `client.ts` = conexão) |
| Telas e visual | `src/ui/components/`, `src/styles/` |
| Imagens oficiais (nomes internos do Dota) | `src/ui/dotaArt.ts` |
| Efeitos sonoros | `src/ui/sfx.ts` (receitas) e `src/ui/sfxEvents.ts` (quando tocam) |

O motor (`src/game`) é puro: recebe um estado e uma ação e devolve o novo estado. Por isso o mesmo código roda no navegador, no anfitrião P2P, no servidor e nas simulações.
# DotaCommander
