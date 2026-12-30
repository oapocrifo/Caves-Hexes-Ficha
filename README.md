# Ficha Caves & Hexes

Ficha de personagem não oficial para o RPG de mesa [Caves & Hexes](https://cavesandhexes.com/). Roda no navegador, sem instalação e sem cadastro, no computador e no celular.

São dois arquivos: `index.html` (a ficha) e `mapas.js` (o editor de mapas, carregado só quando um mapa é aberto).

## O que a ficha faz

- **Personagem:** as 7 classes do SRD. Nível, TAC0, CA, salvaguardas, idiomas, capangas, movimento e bônus de XP são calculados.
- **Inventário:** contêineres dentro de contêineres, arrastar e soltar, carga em moedas, compra com troco, kits e tabela de preços do SRD.
- **Magia:** memorização por círculo, grimório, pergaminhos, usos do Elfo e tabela de Expulsar Mortos-Vivos.
- **Classe:** tabela de níveis, habilidades e referência rápida das regras.
- **Anotações:** um caderno em Markdown com pastas, igual para todos os personagens.
- **Mapas:** editor de desenho com grade.
- **Dados:** fórmulas no formato do Rollem, como `2d6+3` e `4d6k3`.

A ajuda completa está em **Opções > Ajuda**, dentro da ficha.

## Como usar

**No seu computador:** baixe `index.html` e `mapas.js` para a mesma pasta e abra o `index.html` no navegador.

**Num endereço para o grupo, com o GitHub Pages:**

1. Faça um fork deste repositório.
2. No fork, abra **Settings > Pages**.
3. Em **Source**, escolha **Deploy from a branch**. Em **Branch**, escolha `main` e `/ (root)`, e salve.
4. Em alguns minutos a ficha abre em `https://SEU-USUARIO.github.io/Caves-Hexes-Ficha/`.

Fichas, anotações e mapas pessoais ficam salvos no navegador de cada pessoa. Limpar os dados do navegador apaga tudo, então exporte uma cópia de vez em quando.

**Se você usava a versão de um arquivo só:** exporte a ficha em .json na versão antiga e carregue o arquivo nesta. No mesmo endereço, a ficha antiga já aparece na tela inicial.

## Com e sem servidor

Este repositório vem sem servidor. A ficha funciona, e os recursos entre jogadores ficam desligados até você configurar um.

| Recurso | Sem servidor | Com servidor |
| --- | --- | --- |
| Fichas, inventário, magia e anotações | Sim | Sim |
| Mapas pessoais | Sim | Sim |
| Rolagem de dados | Só para você, até recarregar a página | Todos veem na hora, histórico de 30 dias |
| Enviar item para outro jogador | Não (use Copiar código e Colar código) | Sim |
| Mapas comunitários | Não | Todos desenham no mesmo mapa, ao vivo |

## Configurar o servidor

O servidor é um Realtime Database do Firebase, do Google. O plano gratuito (Spark) basta para uma mesa.

1. Entre em [console.firebase.google.com](https://console.firebase.google.com/) com uma conta Google e crie um projeto. O Google Analytics é opcional.
2. No menu lateral, abra **Databases & Storage > Realtime Database** e clique em **Create database**. No console em português os nomes aparecem traduzidos.
3. Escolha a localização e comece no **modo bloqueado** (locked mode).
4. Com o banco criado, abra a aba **Regras** (Rules ou Security Rules). Apague o que estiver lá, cole as [regras abaixo](#regras-do-banco) e clique em **Publicar**.
5. Na aba **Dados** (Data), copie a URL que aparece no topo. Ela termina em `.firebaseio.com` ou `.firebasedatabase.app`.
6. Abra o `index.html` num editor de texto, procure `const FB='';` e cole a URL entre as aspas:

   ```js
   const FB='https://SEU-PROJETO-default-rtdb.firebaseio.com';
   ```

7. Salve e publique o arquivo. Todo o grupo precisa usar a mesma cópia, com a mesma URL.

**Para testar:** abra a ficha em dois navegadores e vá à aba Dados nos dois. O histórico deve mostrar "ao vivo". Role um dado num deles: o resultado aparece no outro.

### Regras do banco

```json
{
  "rules": {
    "rolagens": {
      ".read": true,
      ".indexOn": "t",
      "$k": {
        ".write": "newData.exists() ? !data.exists() : data.child('t').val() < now - 2592000000",
        ".validate": "newData.hasChildren(['q', 'e', 'v', 'r', 't'])",
        "q": { ".validate": "newData.isString() && newData.val().length <= 200" },
        "p": { ".validate": "newData.isString() && newData.val().length <= 200" },
        "e": { ".validate": "newData.isString() && newData.val().length <= 1000" },
        "v": { ".validate": "newData.isString() && newData.val().length <= 2000" },
        "r": { ".validate": "newData.isString() && newData.val().length <= 20000" },
        "d": { ".validate": "newData.isString() && newData.val().length <= 1000" },
        "m": { ".validate": "newData.val() === 1" },
        "t": { ".validate": "newData.val() === now" },
        "$outro": { ".validate": false }
      }
    },
    "fichas": {
      ".read": true,
      ".indexOn": "ts",
      "$id": {
        ".write": true,
        ".validate": "newData.hasChildren(['no', 'ts'])",
        "ts": { ".validate": "newData.val() === now" }
      }
    },
    "cmd": {
      ".read": true,
      "$id": {
        ".write": true,
        "$k": { ".validate": "newData.child('o').isString()" }
      }
    },
    "mapas": {
      ".read": true,
      "$m": {
        ".write": "newData.exists() || data.child('x').val() < now - 2592000000",
        ".validate": "newData.hasChildren(['n', 't', 'm'])",
        "n": { ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 80" },
        "t": { ".validate": "newData.isNumber()" },
        "m": { ".validate": "newData.isNumber()" },
        "x": { ".validate": "newData.isNumber()" },
        "$outro": { ".validate": false }
      }
    },
    "mapae": {
      "$m": {
        ".read": true,
        ".write": "!newData.exists() && root.child('mapas').child($m).child('x').val() < now - 2592000000",
        "$e": {
          ".write": "newData.isString() && root.child('mapas').child($m).exists()",
          ".validate": "newData.isString() && newData.val().length < 1000000"
        }
      }
    },
    "mapaf": {
      "$m": {
        ".read": true,
        ".write": "!newData.exists() && root.child('mapas').child($m).child('x').val() < now - 2592000000",
        "$f": {
          ".write": "!data.exists() && newData.isString() && root.child('mapas').child($m).exists()",
          ".validate": "newData.isString() && newData.val().length < 4000000"
        }
      }
    }
  }
}
```

### Antes de publicar a URL

- A ficha não tem login. Quem tiver a URL consegue ler as rolagens, as fichas abertas e os mapas comunitários, desenhar nesses mapas, mandar itens e mudar PV e XP das fichas abertas. Compartilhe o endereço só com o seu grupo e não escreva dados pessoais na ficha.
- Num repositório público, a URL fica visível no `index.html` e no histórico de commits.
- As anotações e os mapas pessoais não são enviados.
- A ficha usa só a URL. Nunca cole no arquivo uma chave de conta de serviço ou um segredo do banco.
- Para cortar o acesso, troque as regras por `{"rules": {".read": false, ".write": false}}` e publique.
- O plano gratuito aceita [100 conexões ao mesmo tempo](https://firebase.google.com/docs/database/usage/limits). Cada aba da ficha usa de 1 a 4.

### Se algo não funcionar

| O que aparece | O que conferir |
| --- | --- |
| "só neste aparelho" na aba Dados | A URL não foi colada em `const FB`, ou o navegador ainda abre a versão antiga da página |
| "sem conexão, tentando de novo" | A URL está errada ou as regras não foram publicadas |
| "O servidor recusou" | As regras publicadas são diferentes das deste README |
| "Nenhuma outra ficha online" ao enviar um item | O outro jogador precisa estar com a ficha aberta |
| "O editor não carregou" | O `mapas.js` precisa estar na mesma pasta do `index.html` |

### Tela para o mestre

Este repositório não traz uma. Com o servidor ligado, cada ficha aberta grava um resumo em `fichas/ID` e obedece aos comandos gravados em `cmd/ID/CHAVE`, onde `CHAVE` é qualquer texto novo em ordem crescente, como o horário. Quem quiser escrever uma tela de mestre pode usar estes comandos:

| Comando | Efeito |
| --- | --- |
| `{"o":"pv","v":5}` | PV atual passa a ser 5 |
| `{"o":"xp","v":300}` | Soma 300 XP, com o bônus do atributo primário. Negativo desconta |
| `{"o":"it","x":{"i":"ID","n":"Tocha","q":3,"w":0,"c":"corpo","d":"texto"}}` | Edita o item `ID`. Se ele não existir, cria |
| `{"o":"sl","i":"ID","v":"110"}` | Marca os slots do item: 1 marcado, 0 livre |
| `{"o":"del","i":"ID"}` | Exclui o item |

## Quer copiar a ficha?

Fique à vontade. Pode copiar, modificar, hospedar e adaptar para outro sistema. Tudo o que peço é que deixe os créditos que aparecem na página inicial.

O código está sob a licença AGPL-3.0, no arquivo [LICENSE](LICENSE). O `mapas.js` reúne o [Excalidraw](https://github.com/excalidraw/excalidraw) e o React, os dois sob licença MIT, com os avisos no começo do arquivo.

## Créditos do sistema

Caves & Hexes é de Carlos "Malvadeza" Silva, Francisco Siqueira, João Burlamaqui, Rafael Balbi e Rafael Massuia, baseado na OGL 1.0a. As regras, tabelas e listas da ficha vêm do [SRD](https://cavesandhexes.com/), conferido em 30/12/2026.
