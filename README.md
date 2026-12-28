# Passa-tempo

Quebra-cabeças para a fila, o trem e a sala de espera.

**Jogar:** https://matheusharvey.github.io/passa-tempo

## Por que existe

O feed infinito e os vídeos curtos são feitos para prender a atenção pelo maior tempo possível, e isso cobra um preço: ansiedade, comparação e a sensação de que o tempo sumiu. O Passa-tempo é uma alternativa para aqueles minutos soltos do dia. Você abre, resolve uma fase, guarda o celular.

Alguns compromissos guiam o projeto:

- **Sem anúncios e sem pagamentos.** Nada para comprar, nada para destravar.
- **Sem cadastro e sem rastreamento.** O progresso fica só no seu aparelho.
- **Sem pressão.** Não tem cronômetro, ranking, sequência diária nem notificação. Ninguém cobra você por não ter jogado ontem.
- **Com começo, meio e fim.** Cada mundo tem um número fechado de fases. Dá para terminar.
- **Funciona sem internet.** Depois de aberto uma vez, o jogo fica guardado no aparelho. Nada é carregado de servidores de terceiros, nem a fonte.

## Instalar no celular

O Passa-tempo é um site que pode ser instalado como app, sem loja:

- **Android (Chrome):** abra o endereço, toque no menu ⋮ e escolha **Instalar app** ou **Adicionar à tela inicial**.
- **iPhone (Safari):** abra o endereço, toque em **Compartilhar** e escolha **Adicionar à Tela de Início**.

O ícone aparece junto dos outros apps, abre em tela cheia e funciona offline.

**Sobre o progresso:** ele fica salvo no próprio aparelho, no navegador. Limpar os dados do navegador apaga o progresso. No iPhone, o app instalado e o Safari guardam progressos separados, então vale escolher um dos dois para jogar.

## Mundos

| Mundo | O que fazer | Fases |
|---|---|---|
| Tubos | Despejar líquidos até cada tubo ter uma cor só | 30 |
| Embarque | Tocar nos passageiros com caminho livre até a saída e embarcar cada um no ônibus da sua cor | 30 |
| Saída | Deslizar os blocos para tirar o bloco laranja do tabuleiro | 30 |
| Rolar | Rolar um bloco em 3D até ele cair em pé no buraco | 30 |
| Dobra | Juntar números iguais até chegar à meta, no estilo 2048 | 30 |
| Desmonte | Desmontar gabinete de PC, notebook e micro-ondas na ordem dos manuais de serviço | 15 |

As fases foram geradas e conferidas por programas que resolvem cada uma, então todas têm solução, e a meta de estrelas é a menor quantidade de jogadas possível (ou perto disso, nos Tubos).

No Desmonte, a ordem, os tipos e as quantidades de parafusos seguem guias de desmontagem e manuais de serviço reais. Os equipamentos são genéricos, sem marca. O passo de descarregar o capacitor do micro-ondas é só uma representação: na vida real, isso é perigoso e é trabalho de técnico.

## Como publicar no GitHub Pages

1. Envie todos os arquivos desta pasta para a raiz do repositório.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. Em alguns minutos o jogo fica disponível no endereço acima.
4. Ao publicar uma versão nova, mude o número de `VERSAO` no `sw.js` (por exemplo, `passa-tempo-2`). Assim os aparelhos que já instalaram baixam a atualização.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O jogo inteiro, com a fonte embutida |
| `manifest.webmanifest` | Nome, cores e ícones do app instalado |
| `sw.js` | Guarda o jogo no aparelho para abrir sem internet |
| `icone-*.png`, `apple-touch-icon.png`, `favicon.png` | Ícones |
| `OFL-Nunito.txt` | Licença da fonte Nunito |

## Tecnologia

HTML, CSS e JavaScript num arquivo só, desenhado em Canvas 2D, com sons sintetizados pelo navegador (Web Audio). Não usa bibliotecas nem servidor. A fonte é a [Nunito](https://github.com/googlefonts/nunito), sob a SIL Open Font License 1.1.

---

Feito por Matheus "Harvey" Jeronimo.
