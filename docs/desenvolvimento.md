# Desenvolvimento

## Estrutura

```text
Weather-pixel/
├── 10-today.owl            # widget instalado no omalauncher
├── screenshots/
│   ├── widget.png          # tile gerado por owl-check
│   └── screen.png          # tela completa gerada por owl-check
├── README.md
├── LICENSE
└── docs/
    ├── instalacao.md
    ├── configuracao.md
    ├── fontes-de-dados.md
    └── desenvolvimento.md
```

## Linguagem

O arquivo usa `meta { owl: 27 }`, `fps: 10` e `requires { pacman: [] }`. Os textos ficam em `strings { ... }`; valores que mudam com o usuário usam `state ... persist`; valores derivados usam `let`. Os ícones são components OWL com `Canvas` e `sprite`, sem imagens externas além da fonte.

## Validar

```sh
owl-check 10-today.owl
```

O comando imprime erros, avisos, o caminho da PNG do tile e, como há `screen { }`, o caminho da PNG da tela completa. Erros também aparecem em `.errors/10-today.owl.txt`.

## Atualizar as capturas

```sh
owl-check 10-today.owl
cp ~/.config/omalauncher/widgets/.preview/10-today.owl.png       screenshots/widget.png
cp ~/.config/omalauncher/widgets/.preview/10-today.owl.screen.png screenshots/screen.png
```

As PNGs são geradas com dados reais no tamanho usado pelo launcher. Se você alterar o layout no `layout.toml`, rode `owl-check` de novo antes de copiar.

Ocorre às vezes de o launcher gravar `.screen.png` completamente transparente — uma falha da `Presentation` usada no preview, não do widget. Nesse caso, verifique a imagem antes de copiá-la (por exemplo, com PIL: se todos os pixels forem `(0, 0, 0, 0)`, descarte-a). Repita `owl-check` ou mantenha a última captura válida; `screenshots/screen.png` deste repositório é a última boa, tirada antes do ajuste de `fontSize` no componente `Stat`.

## Convenções

- Nunca colocar chaves, tokens ou senhas no `.owl`; se alguma API passar a exigir autenticação, usar `state key = null secret`.
- Preferir `http()` a `cmd("curl ...")`; isso mantém o widget funcionando sem Linux.
- Manter cada tradução em seu bloco em `strings`, em vez de espalhar textos pelo código.
- Testar alterações com `owl-check` antes de publicar, pois o arquivo salvo aparece no telefone em segundos.

## Limitações conhecidas

- A fonte pixel depende de acesso à URL do Google Fonts; sem internet, o visual pode cair para a fonte padrão do launcher.
- Sem cidade e sem localização autorizada, o Open-Meteo não pode buscar o clima; use wttr.in ou informe uma cidade.

## Publicar

```sh
git init -b main
git add .
git commit -m "Weather Pixel: widget de clima pixel art para omalauncher"
gh repo create Weather-pixel --public --source=. --remote=origin --push \
  --description "Widget de clima pixel art para omalauncher com wttr.in e Open-Meteo"
```
