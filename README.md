# LarpGrep

Um fork pessoal do [Pictogrep](https://github.com/tiagohierath/pictogrep) para organizar e encontrar imagens numa biblioteca local.

Reuni aqui coisas que achei interessantes para o meu uso pessoal, no meu setup de desenho. É um projeto independente e experimental, não uma versão oficial do Pictogrep.

## Telas

As capturas abaixo foram feitas com uma biblioteca de demonstração vazia. Não incluem imagens pessoais nem conteúdo adulto; por isso, mostram a interface, não uma coleção preenchida.

| PC | Celular Android |
| --- | --- |
| ![Interface do LarpGrep no PC](larpgrep-desktop-empty-library.png) | ![Interface do LarpGrep no celular](larpgrep-mobile-empty-library.png) |

## O que faz

- Organiza imagens locais em biblioteca e pastas, com busca por nome e por significado visual.
- Abre imagens num visualizador com imagens semelhantes e permite montar storyboards.
- Inclui ferramentas de Pinterest e uma extensão para enviar imagens ou páginas compatíveis ao app do PC.
- Traz uma interface web responsiva e um portal local para consultar a biblioteca, baixar imagens, enviar várias imagens e organizar coleções pelo celular.

## Downloads

Os arquivos de teste estão na página de [releases do LarpGrep](https://github.com/dopaminex2/LarpGrep/releases). Esta primeira compilação é de prévia para Linux x86-64. **Ainda não há APK Android nem instalador para Windows.** No celular, o cliente atual é o portal no navegador Android.

## Instalar no Linux

1. Baixe `larpgrep-linux-amd64.tar.gz` e `larpgrep-linux-amd64.tar.gz.sha256` na release.
2. Na pasta dos downloads, confira o checksum:

   ```bash
   sha256sum -c larpgrep-linux-amd64.tar.gz.sha256
   ```

3. Extraia o app para uma pasta permanente e crie os atalhos:

   ```bash
   mkdir -p "$HOME/.local/opt/larpgrep"
   tar -xzf larpgrep-linux-amd64.tar.gz -C "$HOME/.local/opt/larpgrep"
   "$HOME/.local/opt/larpgrep/larpgrep-linux-amd64" install-desktop
   ```

4. Abra **LarpGrep** no menu de aplicativos. O primeiro início pode baixar o modelo de busca por imagem; a busca por nome funciona sem ele.

Este pacote é para Linux x86-64 (a maioria dos PCs Intel e AMD). Mantenha o arquivo na pasta permanente porque os atalhos apontam para ele.

## Instalar a extensão do navegador

1. Baixe e extraia `LarpGrep-browser-extension-0.2.1.zip` para uma pasta permanente.
2. Abra `chrome://extensions`, `brave://extensions`, `edge://extensions` ou `vivaldi://extensions`.
3. Ative o **Modo do desenvolvedor**, clique em **Carregar sem compactação** e selecione a pasta extraída.
4. Deixe o LarpGrep aberto no PC. Clique com o botão direito numa imagem ou página compatível e escolha **Enviar para LarpGrep**.

## Usar no Android

O Poco X7 Pro pode usar o portal no navegador, sem APK. O portal ainda precisa de HTTPS com certificado confiável para o endereço do PC; o QR não instala nem aprova certificados. Não encaminhe a porta do portal no roteador.

1. Conecte o celular e o PC à mesma rede Wi-Fi.
2. Configure o HTTPS no PC conforme [`docs/mobile-portal.md`](docs/mobile-portal.md). O certificado deve corresponder ao endereço usado e ser confiável pelo Android.
3. No app do PC, abra **Abrir biblioteca no celular** e escolha **Gerar QR**.
4. Leia o QR com a câmera do celular e abra o endereço no navegador. O QR é de uso único e expira em três minutos.

No portal, dá para navegar e baixar imagens, criar ou renomear coleções, e enviar várias imagens do celular. **Encerrar acesso** no PC revoga a sessão.

## Extensão e cliente

O programa Go no PC mantém a biblioteca, os downloads, as pastas, a busca e os storyboards. A extensão do navegador tem opções de clique direito para mandar imagens e páginas ao LarpGrep local. O portal do celular é uma interface web pareada por QR; ele não é um aplicativo Android instalado.

## Rodar a partir do código

Requer Go 1.25 ou mais recente:

```bash
go build -o larpgrep .
./larpgrep web
```

A integração do mecanismo de importação do Pinterest pode precisar de Python 3.10 ou mais recente e `curl_cffi`:

```bash
python3 -m venv .venv
.venv/bin/pip install 'curl_cffi>=0.11'
```

## Créditos e licença

Este projeto deriva do Pictogrep. O código mantém os avisos de autoria e a licença MIT original em [`LICENSE`](LICENSE). As alterações deste fork são voltadas ao uso pessoal e podem mudar.
