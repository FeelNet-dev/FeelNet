# FeelNet TV — portal inicial para Media Station X

## Arquivos

- `msx/start.json`: parâmetro inicial que o MSX carrega.
- `msx/data/launch.json`: tela inicial do portal, com um botão que abre o repositório FeelNet no GitHub.

## Publicar no GitHub Pages

1. Copie a pasta `msx` para a raiz do repositório que publica o site.
2. Aguarde o GitHub Pages publicar os arquivos. Se o repositório publica uma pasta de build (`docs`, `dist` ou outra), coloque `msx` dentro dessa pasta publicada.
3. Confirme que estes endereços abrem e mostram JSON no navegador:
   - `https://feelnet.online/msx/start.json`
   - `https://feelnet.online/msx/data/launch.json`
4. No app Media Station X, abra **Settings → Start Parameter → Setup**, informe `feelnet.online` e ative a opção de segurança/HTTPS.

O DNS do domínio deve apontar para o GitHub Pages, e `feelnet.online` também precisa estar configurado como domínio personalizado em **Settings → Pages** do repositório.

## Personalizar

Edite `msx/data/launch.json` para adicionar itens e ações da FeelNet. O botão atual abre o repositório no GitHub; ele não reproduz streams. Para adicionar canais, substitua ou complemente essa ação com os URLs de mídia/playlist e ações compatíveis com MSX.
