# Fontes de dados e privacidade

O widget usa `http()` do Android. Não executa `curl`, `jq` ou qualquer comando no Linux e não precisa de serviços em segundo plano.

## Requisições

| Origem | Quando | Dados enviados |
| --- | --- | --- |
| `https://wttr.in/...?format=j1` | Fonte wttr.in, com cidade, coordenadas autorizadas ou estimativa por IP | Nome da cidade codificado em URL, ou latitude/longitude com duas casas decimais; sem cidade e sem localização, o próprio IP informa a região |
| `https://geocoding-api.open-meteo.com/v1/search?...` | Fonte Open-Meteo com cidade digitada | Nome antes da vírgula e idioma do telefone |
| `https://api.open-meteo.com/v1/forecast?...` | Fonte Open-Meteo com coordenadas | Latitude e longitude com duas casas decimais, mais os campos de clima solicitados na URL |
| `https://raw.githubusercontent.com/google/fonts/.../PressStart2P-Regular.ttf` | Sempre que a fonte pixel é usada | Nenhum dado do usuário |
| `https://www.yr.no/...` | Somente ao tocar no botão | Abre o navegador nas coordenadas exibidas |

## Dados do telefone

- `android.location`: usado somente depois de autorização explícita na tela completa.
- `android.apps`: lido para encontrar um aplicativo de clima instalado quando você toca em “clima do celular”; a lista não é enviada para lugar algum.
- `clock`: usado para a data, a hora e os rótulos de previsão.

## Chaves e tokens

Não há API key, token ou senha no arquivo. O widget não usa `state ... secret`, `post()` nem cabeçalhos de autorização. Isso também significa que as fontes precisam continuar funcionando sem cadastro.

## Persistência

Ficam salvos no dispositivo: `city`, `unitChoice` e `feed`. Não há histórico de localizações nem registro de uso.

## Disponibilidade

Se uma fonte falhar, o widget mostra “offline” na idioma correspondente e mantém a última resposta enquanto a fonte estiver pausada. Trocar entre wttr.in e Open-Meteo é útil quando um dos serviços está fora do ar ou informa previsão diferente para a sua região.
