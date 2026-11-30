# Weather Pixel

Widget de clima em **pixel art** para o [omalauncher](https://github.com/SimonSchubert/omalauncher), escrito na linguagem OWL. O arquivo instalado no launcher se chama `10-today.owl`; este repositório se chama `Weather-pixel`.

Ele mostra a temperatura atual, sensação térmica, máxima e mínima, condição do céu, índice UV, vento, umidade, pressão, visibilidade, chance de chuva, nascer/pôr do sol, fase da lua e previsões de 24 horas e 3 dias. Toque no tile para abrir a tela completa.

## Capturas

| Tile na tela inicial | Tela aberta ao tocar no tile |
| :---: | :---: |
| ![Tile do Weather Pixel na tela inicial](screenshots/widget.png) | ![Tela completa do Weather Pixel](screenshots/screen.png) |
| Resumo compacto no widget: temperatura, condição, mínima/máxima, sensação térmica e dados rápidos (UV, vento, umidade, pressão, visibilidade, nascer/pôr do sol, chance de chuva). | Tela completa com cidade, fonte de dados (wttr.in / Open-Meteo), ícone pixel animado, blocos de detalhes e previsão de 24 horas com gráfico de temperatura e chance de chuva. |

As imagens foram geradas com `owl-check 10-today.owl` e dados reais. O tile aparece com 4x2 células neste telefone; a tela completa tem 1080x2181 px.

## Recursos

- Ícones animados em pixel art desenhados com `Canvas` (sol, lua, nuvem, chuva, neve, tempestade e névoa), a 10 quadros por segundo para economizar bateria.
- Fonte pixel **Press Start 2P** carregada da internet.
- Duas fontes de dados selecionáveis na tela: **wttr.in** e **Open-Meteo**.
- Cidade digitada, localização do telefone (sob permissão) ou estimativa por IP quando usando wttr.in.
- Alternância entre °C e °F com persistência da escolha.
- Preferências de cidade, unidade e fonte salvas no dispositivo.
- Atualização automática: relógio a cada minuto, clima a cada 30 minutos e geocodificação a cada 24 horas; arraste para baixo na tela para atualizar.
- 15 traduções: `en`, `id`, `es`, `pt`, `de`, `zh`, `ru`, `ja`, `uk`, `fr`, `tr`, `it`, `vi`, `ar`, `fa`.
- Botões para abrir um aplicativo de clima instalado no telefone e para abrir o yr.no nas coordenadas exibidas.

## Requisitos

- omalauncher com suporte a OWL 27 ou superior.
- Android com acesso à internet para as requisições `http()` e para a fonte pixel.
- **Nenhum pacote `pacman`**: o widget não usa `cmd()`, `run()` nem `terminal()`; portanto `requires { pacman: [] }` está correto.
- Opcional: permitir o uso da localização quando o botão “use my location” aparecer na tela completa.

## Instalação

```sh
cp 10-today.owl ~/.config/omalauncher/widgets/
owl-check ~/.config/omalauncher/widgets/10-today.owl
```

O launcher coloca o widget na home usando `page: 1`, `order: 1` e `size: 4x3` como valores iniciais. Para reposicionar ou redimensionar depois, edite `~/.config/omalauncher/home/layout.toml`, não o campo `size:` do arquivo. Veja [docs/instalacao.md](docs/instalacao.md).

## Uso rápido

- Toque no tile para abrir a tela completa.
- Digite uma cidade no campo do topo e pressione Enter; deixe vazio para voltar ao modo automático.
- Toque na temperatura para alternar °C/°F.
- Toque em `wttr.in` ou `open-meteo` para escolher a fonte.
- Toque em “use my location” para autorizar o uso da localização do telefone.
- Arraste para baixo na tela completa para atualizar.

Detalhes em [docs/configuracao.md](docs/configuracao.md).

## Fontes de dados e privacidade

O widget usa `http()` do Android, então não depende de Linux em execução. As requisições vão para wttr.in, Open-Meteo (previsão e geocodificação) e para o repositório da fonte Press Start 2P. Não há chaves de API nem tokens no arquivo. Cidade e coordenadas são enviadas apenas para buscar o clima; a localização só é usada depois de autorização explícita. Veja [docs/fontes-de-dados.md](docs/fontes-de-dados.md).

## Documentação

- [Instalação](docs/instalacao.md)
- [Configuração e uso](docs/configuracao.md)
- [Fontes de dados e privacidade](docs/fontes-de-dados.md)
- [Desenvolvimento](docs/desenvolvimento.md)

## Licença

MIT. Veja [LICENSE](LICENSE).
