# Oma Search

Widget para o [Omalauncher](https://github.com/SimonSchubert/omalauncher) com acesso rápido à pesquisa do Google e ao Google AI Mode, seguindo as cores do tema atual do Omarchy.

![Prévia do widget](docs/screenshots/widget-preview.png)

## Recursos

- Pesquisa textual pelo Google.
- Pesquisa por voz usando o reconhecimento de fala do Android.
- Botão AI Mode (`udm=50`).
- Botão da aplicação Google.
- Layout compacto horizontal e layout vertical para tiles estreitos.
- Cores adaptadas automaticamente ao tema do Omalauncher.
- Nenhum pacote Linux adicional necessário.

![Widget em tela cheia](docs/screenshots/widget-screen.png)

## Base e créditos

Este widget é adaptado de [google search](https://github.com/SimonSchubert/omarchy-widgets/tree/main/widgets/bokarev-a/google-search), de **bokarev-a**, que por sua vez adapta o widget [chrome](https://github.com/SimonSchubert/omarchy-widgets/tree/main/widgets/nicomaure/chrome), de **nicomaure**. Os dois são licenciados sob a licença MIT; os créditos e os links estão também no cabeçalho de `oma-search.owl`.

Alterações e manutenção: [edevsiv](https://github.com/edevsiv).

## Requisitos

- Android com Omalauncher instalado.
- Omalauncher com suporte a OWL 16 ou superior.
- Aplicativo Google instalado (`com.google.android.googlequicksearchbox`).
- Permissão de microfone para a pesquisa por voz.

## Instalação

### Instalação manual

1. Copie `oma-search.owl` para:

   ```text
   ~/.config/omalauncher/widgets/
   ```

2. Valide o widget:

   ```bash
   owl-check ~/.config/omalauncher/widgets/oma-search.owl
   ```

3. Adicione o widget à tela inicial pelo editor/layout do Omalauncher.

As alterações salvas são recarregadas automaticamente pelo Omalauncher.

### Instalação pelo terminal

Dentro do clone deste repositório:

```bash
cp oma-search.owl ~/.config/omalauncher/widgets/
owl-check ~/.config/omalauncher/widgets/oma-search.owl
```

## Como usar

### Pesquisa textual

Toque no campo **Pesquise no Google**, digite a pesquisa e pressione Enter. O resultado será aberto no Google.

### Pesquisa por voz

Toque no ícone de microfone. Na primeira utilização, conceda a permissão de microfone ao Omalauncher. Fale a consulta; ao finalizar, o Google será aberto com o texto reconhecido.

Toque novamente no microfone para interromper a escuta.

### AI Mode

Toque no ícone de estrela para abrir o Google AI Mode diretamente.

### Aplicativo Google

Toque no logotipo do Google para abrir o aplicativo Google.

## Tema e aparência

O widget não fixa cores. Ele usa as variáveis de tema do Omalauncher, incluindo `accent`, `foreground`, `surface`, `muted`, `red` e `corners`. Assim, sua aparência acompanha o tema Linux ativo.

## Estrutura

```text
oma-search.owl                    # Widget
docs/screenshots/widget-preview.png
docs/screenshots/widget-screen.png
LICENSE                            # Licença MIT
```

## Desenvolvimento e validação

Depois de modificar o arquivo:

```bash
owl-check oma-search.owl
```

O comando verifica a sintaxe e gera imagens de prévia em `.preview/`.

## Limitações

- A pesquisa por voz depende do reconhecedor de fala e das permissões do Android.
- O AI Mode depende da disponibilidade regional e da versão do Google.
- O widget abre os serviços oficiais do Google; não contém uma implementação própria de IA.

## Licença

MIT. Consulte [`LICENSE`](LICENSE).
