# Guerra de Pipas

Jogo mobile de duelo de pipas com mecânica estilo crash: escolha a pipa, aposte em **Cashout** (sacar antes do corte) e/ou **Ganhador** (vencedor do duelo), e acompanhe o multiplicador subir até a linha estourar.

![Guerra de Pipas](guerra-de-linha-bg.png)

## Como jogar

1. Abra `index.html` no navegador (Chrome, Safari ou Firefox).
2. No lobby (10s), escolha **AZUL** ou **VERMELHA**.
3. Ative **Cashout** e/ou **Ganhador** e defina os valores (mín. R$ 1,00).
4. Durante o duelo, toque **SACAR** ou na tela para garantir o cashout antes do corte.
5. Se apostou em **Ganhador**, ganha 1,9x se sua pipa vencer o duelo.

## Rodar localmente

```bash
cd Guerra-de-Linha
python3 -m http.server 8080
```

Acesse: http://localhost:8080

> Também funciona abrindo o arquivo direto (`file://`), mas um servidor local evita restrições de áudio em alguns navegadores.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `guerra-de-linha`).
2. Envie este projeto:

```bash
git remote add origin https://github.com/andersonjacob83/guerra-de-linha.git
git push -u origin main
```

3. No GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
4. Branch: `main`, pasta: `/ (root)`.
5. O jogo ficará em `https://andersonjacob83.github.io/guerra-de-linha/`.

## Estrutura

| Arquivo | Descrição |
|---------|-----------|
| `index.html` | Entrada principal (GitHub Pages) |
| `guerra-de-linha.html` | Cópia espelhada do jogo |
| `guerra-de-linha-bg.png` | Fundo da laje |
| `guerra-de-linha-bg.jpg` | Variante alternativa do fundo |

## Recursos

- Canvas 2D com pipas, garotos, linha e animação de corte
- Áudio procedural (hip hop, vento, tensão no duelo, vozes no corte)
- Histórico de duelos e ranking de ganhadores simulados
- Layout responsivo para mobile
- RNG com `crypto.getRandomValues`

## Observações

- Demo com saldo fictício (R$ 100,00). Não é produto de apostas real.
- Vídeo de fundo opcional: se quiser, adicione um MP4 e restaure a tag `<video>` no HTML.

## Licença

MIT — use e adapte livremente.
