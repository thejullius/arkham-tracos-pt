# Traços de Arkham Horror LCG em português

Os traços (*traits*) das cartas de Arkham Horror: The Card Game, do inglês para o português do Brasil, conferidos nas
cartas físicas da edição brasileira.

- **Lista dos traços:** https://thejullius.github.io/arkham-tracos-pt/
- **Página de revisão (ajude a conferir):** https://thejullius.github.io/arkham-tracos-pt/revisar/
- **Dados:** [`tracos.json`](tracos.json)

## Como ler

Cada traço tem o inglês, o português e a situação:

- **Conferido:** alguém leu o traço impresso na carta física em português. A lista diz quem conferiu e em qual carta.
- **Não conferido:** sugestão que ninguém conferiu ainda na carta. Vem do glossário de um projeto de fã, do
  pt.arkhamdb, de imagens em português ou de tradução por IA, e pode estar errada.

Entram os traços das caixas do capítulo 1, da Caixa Básica até A Cidade Submersa (campanha e investigador).

## Usar no seu projeto

Na lista há botões para baixar em JSON (`{"Vault": "Cofre", ...}`), CSV ou Markdown. O `tracos.json` traz tudo:

```json
{
  "en": "Vault",
  "pt": "Cofre",
  "conferido": true,
  "origem": "sugestão IA",
  "revisor": "Júlio Gonçalves",
  "caixa": "A Cidade Submersa",
  "carta": "Undersea Vault",
  "data": "2026-12-25",
  "caixas": ["A Cidade Submersa"],
  "sugestao_anterior": "Câmara"
}
```

`origem` é de onde veio a sugestão antes da conferência; `caixas`, as caixas em que o traço aparece;
`sugestao_anterior` só existe quando a carta mostrou outra coisa. O nome da carta sai em inglês quando o ArkhamDB não
tem o nome em português.

## Ajudar a conferir

1. Abra a [página de revisão](https://thejullius.github.io/arkham-tracos-pt/revisar/) e escreva seu nome. Cartas de
   campanha: escolha a caixa que você tem. Cartas de investigador: escolha "Investigador"; elas vêm de todas as
   expansões juntas, em montes por classe, tipo e nível.
2. Ache a carta indicada, compare o traço impresso com a sugestão e clique em Aprovado. Se estiver diferente, digite
   o que está impresso.
3. Clique em **Exportar revisões** e envie o arquivo para quem te passou o link.

Seu nome entra na lista ao lado dos traços que você conferiu. As páginas são geradas por script: mande o
arquivo exportado, não um pull request no HTML.

## Aviso

Projeto de fã, sem ligação com a Fantasy Flight Games nem com a Galápagos Jogos. Arkham Horror: The Card Game, os nomes
das cartas e os ícones dos conjuntos pertencem à Fantasy Flight Games. Os dados das cartas vêm do ArkhamDB.
