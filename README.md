# Ficha Caves & Hexes

Ficha não oficial para o RPG de mesa [Caves & Hexes](https://cavesandhexes.com/). Roda no navegador do computador ou do celular, sem instalação nem cadastro.

- `index.html`: a ficha
- `mapas.js`: o editor de mapas, carregado só ao abrir um mapa

## Quer copiar a ficha?

Fique à vontade para copiar, modificar, hospedar e adaptar para outro sistema. Tudo o que peço é que deixe os créditos da página inicial.

Código sob [AGPL-3.0](LICENSE). O `mapas.js` reúne o [Excalidraw](https://github.com/excalidraw/excalidraw) e o React, ambos MIT, com os avisos no começo do arquivo.

## O que a ficha faz

- **Personagem:** 7 classes do SRD, com nível, TAC0, CA, salvaguardas, idiomas, capangas, movimento e bônus de XP calculados
- **Inventário:** contêineres dentro de contêineres, arrastar e soltar, carga em moedas, compra com troco, kits e preços do SRD
- **Magia:** memorização por círculo, grimório, pergaminhos, usos do Elfo e Expulsar Mortos-Vivos
- **Classe:** níveis, habilidades e referência rápida das regras
- **Anotações:** caderno em Markdown com pastas, o mesmo para todos os personagens
- **Mapas:** desenho com grade
- **Dados:** fórmulas do Rollem, como `2d6+3` e `4d6k3`

Ajuda completa em **Opções > Ajuda**, na ficha.

## Como usar

**No computador:** baixe os dois arquivos para a mesma pasta e abra o `index.html`.

**No GitHub Pages, para o grupo:**

1. Faça um fork deste repositório.
2. No fork, abra **Settings > Pages**.
3. Escolha **Deploy from a branch**, `main` e `/ (root)`. Salve.
4. Em alguns minutos, abra `https://SEU-USUARIO.github.io/Caves-Hexes-Ficha/`.

Fichas, anotações e mapas pessoais ficam no navegador de cada pessoa. Limpar os dados do navegador apaga tudo: exporte cópias de vez em quando.

**Vindo da versão de um arquivo só:** exporte a ficha em .json e carregue nesta. No mesmo endereço, ela já aparece na tela inicial.

## Com e sem servidor

Este repositório vem sem servidor. Os recursos entre jogadores ficam desligados até você configurar um.

| Recurso | Sem | Com |
| --- | --- | --- |
| Fichas, inventário, magia, anotações e mapas pessoais | Sim | Sim |
| Rolagem de dados | Só para você, até recarregar a página | Todos veem na hora, histórico de 30 dias |
| Enviar item a outro jogador | Não (use Copiar código e Colar código) | Sim |
| Mapas comunitários | Não | Todos desenham juntos, ao vivo |

## Configurar o servidor

A ficha usa o Realtime Database do Firebase, do Google. O plano gratuito (Spark) basta para uma mesa.

1. Com uma conta Google, crie um projeto em [console.firebase.google.com](https://console.firebase.google.com/). O Google Analytics é opcional.
2. Em **Databases & Storage > Realtime Database**, clique em **Create database**. No console em português, os nomes aparecem traduzidos.
3. Escolha a localização e o **modo bloqueado** (locked mode).
4. Na aba **Regras** (Rules ou Security Rules), troque tudo pelas [regras abaixo](#regras-do-banco) e clique em **Publicar**.
5. Na aba **Dados** (Data), copie a URL do topo. Ela termina em `.firebaseio.com` ou `.firebasedatabase.app`.
6. No `index.html`, procure `const FB='';` e cole a URL entre as aspas:

   ```js
   const FB='https://SEU-PROJETO-default-rtdb.firebaseio.com';
   ```

7. Salve e publique. Todo o grupo precisa usar a mesma cópia, com a mesma URL.

**Teste:** abra a ficha em dois navegadores, na aba Dados. O histórico deve mostrar "ao vivo", e o que um rola aparece no outro.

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

- **A ficha não tem login.** Quem tiver a URL lê as rolagens, as fichas abertas e os mapas comunitários, desenha nesses mapas, manda itens e muda PV e XP das fichas abertas. Compartilhe só com o grupo e não escreva dados pessoais.
- Num repositório público, a URL fica visível no `index.html` e no histórico de commits.
- Anotações e mapas pessoais não são enviados.
- A ficha usa só a URL. Nunca cole no arquivo uma chave de conta de serviço ou um segredo do banco.
- Para cortar o acesso, publique estas regras: `{"rules": {".read": false, ".write": false}}`.
- O plano gratuito aceita [100 conexões ao mesmo tempo](https://firebase.google.com/docs/database/usage/limits). Cada aba da ficha usa de 1 a 4.

### Se algo não funcionar

| Aviso | Causa |
| --- | --- |
| "só neste aparelho" na aba Dados | `const FB` está vazio, ou o navegador ainda abre a versão antiga da página |
| "sem conexão, tentando de novo" | URL errada ou regras não publicadas |
| "O servidor recusou" | Regras diferentes das deste README |
| "Nenhuma outra ficha online" | Ninguém mais está com a ficha aberta |
| "O editor não carregou" | `mapas.js` fora da pasta do `index.html` |

### Tela para o mestre

Não vem neste repositório. Para escrever uma, leia os resumos das fichas abertas em `fichas/ID` e grave comandos em `cmd/ID/CHAVE`. `CHAVE` é qualquer texto novo em ordem crescente, como o horário.

| Comando | Efeito |
| --- | --- |
| `{"o":"pv","v":5}` | PV atual vira 5 |
| `{"o":"xp","v":300}` | Soma 300 XP com o bônus do atributo primário. Negativo desconta |
| `{"o":"it","x":{"i":"ID","n":"Tocha","q":3,"w":0,"c":"corpo","d":"texto"}}` | Edita o item `ID`, ou cria se ele não existir |
| `{"o":"sl","i":"ID","v":"110"}` | Marca os slots do item: 1 marcado, 0 livre |
| `{"o":"del","i":"ID"}` | Exclui o item |

## Créditos do sistema

Caves & Hexes é de Carlos "Malvadeza" Silva, Francisco Siqueira, João Burlamaqui, Rafael Balbi e Rafael Massuia, baseado na OGL 1.0a. Regras, tabelas e listas vêm do [SRD](https://cavesandhexes.com/), conferido em 30/12/2026.
