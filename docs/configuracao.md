# Configuração e uso

## Cidade

Na tela completa, o campo no topo aceita um nome de cidade. Pressione Enter para salvar. O texto fica em `state city`, com `persist`, e é usado com `enc()` nas URLs.

- Vazio: modo automático. Com wttr.in, o clima é estimado pelo IP; com Open-Meteo, é usada a localização do telefone ou, na falta dela, a área informada pelo próprio wttr.in.
- Com texto: a cidade tem prioridade. Na geocodificação do Open-Meteo, o widget usa apenas o trecho antes da vírgula (`trim(split(city, ",")[0])`), pois o serviço trabalha com nomes de localidade.

## Localização

O widget declara `source here = android.location`, mas não pede permissão sozinho. O botão “use my location” aparece apenas quando o Android já expôs o dado e a permissão ainda não foi dada; ao tocar nele, `location("request")` abre a solicitação.

Quando autorizada, a localização é usada com duas casas decimais no wttr.in e com a precisão disponível no Open-Meteo. Sem cidade e sem localização, o Open-Meteo não tem coordenadas e o widget continua usando o wttr.in.

## Unidade

A unidade inicial segue o país ou fuso horário do local: EUA, Libéria, Mianmar e alguns fusos da América são exibidos em °F; os demais, em °C. Toque na temperatura grande da tela completa para alternar. A escolha fica em `state unitChoice`, com `persist`, e continua valendo mesmo se você trocar de cidade ou de fonte.

## Fonte de dados

Na tela completa, os botões `wttr.in` e `open-meteo` escolhem a origem de todos os números exibidos. A preferência fica em `state feed`, com `persist`. Trocar de fonte não apaga cidade, unidade ou permissão de localização.

## Atualização

| Dado | Intervalo |
| --- | --- |
| Relógio | 1 minuto |
| Clima | 30 minutos |
| Geocodificação da cidade | 24 horas |
| Tela completa | arraste para baixo para `refresh()` |

Uma fonte com URL `null` fica pausada e mantém a última resposta; é por isso que os dados do wttr.in não aparecem misturados com os do Open-Meteo.

## Tela completa

- **Agora:** ícone animado, temperatura, condição, sensação térmica, máxima/mínima e localidade.
- **Grade de dados:** vento, umidade, chuva de hoje, UV, pressão e visibilidade.
- **Próximas 24 horas:** ícone e chance de chuva a cada 3 horas, com curva de temperatura.
- **Próximos 3 dias:** ícone, chance de chuva e faixa de temperatura em escala compartilhada.
- **Sol e lua:** nascer, pôr, fase e percentual iluminado.
- **Ações:** “clima do celular” abre um aplicativo de clima instalado; “abrir yr.no ↗” abre o yr.no nas coordenadas mostradas.

## Idiomas

O arquivo define suas textos em `strings { ... }` para: inglês, indonésio, espanhol, português, alemão, chinês, russo, japonês, ucraniano, francês, turco, italiano, vietnamita, árabe e persa. O widget segue o idioma do telefone quando há uma entrada correspondente.

Alguns rótulos ainda são fixos no arquivo, independentemente do idioma: “chuva” no segundo bloco do tile e “clima do celular” no botão da tela completa. Veja [desenvolvimento.md](desenvolvimento.md#limitações-conhecidas).
