# Instalação

## No omalauncher

1. Copie `10-today.owl` para a pasta de widgets do launcher:

   ```sh
   cp 10-today.owl ~/.config/omalauncher/widgets/10-today.owl
   ```

2. Valide e gere a pré-visualização:

   ```sh
   owl-check ~/.config/omalauncher/widgets/10-today.owl
   ```

   O comando espera o launcher carregar o arquivo, imprime erros de compilação e problemas de execução e mostra os caminhos das PNGs do tile e da tela completa.

3. O launcher coloca o widget automaticamente na home com `page: 1`, `order: 1` e `size: 4x3`. Se o arquivo `~/.config/omalauncher/home/layout.toml` já tiver uma entrada para ele, essa entrada prevalece: neste telefone o widget está em 4x2 células, em `x=2 y=0`.

4. Para mover ou redimensionar, edite `~/.config/omalauncher/home/layout.toml`. O campo `size:` do `.owl` vale apenas na primeira colocação.

5. Para abrir o arquivo no editor do launcher:

   ```sh
   omarchy-edit ~/.config/omalauncher/widgets/10-today.owl
   ```

## Verificação

`owl-check` imprime algo como:

```text
10-today.owl: compiles
  preview: .../.preview/10-today.owl.png (4x2 cells, 693x372 px, with live data)
  on home: 4x2 cells at x=2 y=0, as .../home/layout.toml has it
  screen: .../.preview/10-today.owl.screen.png (1080x2181 px, opened full screen, with live data)
```

Se houver erro, ele também é gravado em `.errors/10-today.owl.txt` e aparece no próprio tile. Avisos (`runtime:`, `warning:`) não impedem a compilação.

## Pacotes

Não é necessário instalar nada com `pacman`: o widget não executa comandos de shell. A declaração no arquivo já é:

```owl
requires { pacman: [] }
```
