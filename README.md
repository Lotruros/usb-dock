# SwitchCast Web Receiver

Um receptor em formato de Web App para o SwitchCast. Ele utiliza tecnologias modernas do navegador (WebUSB e WebCodecs) para conectar via cabo e renderizar o vídeo com baixíssima latência direto no browser, sem precisar instalar APKs ou executáveis.

## Como testar

O protocolo WebUSB possui restrições rígidas de segurança por parte dos navegadores. Para testá-lo, você deve seguir uma destas abordagens:

### Opção 1: Servidor Local (Recomendado)
A API WebUSB funciona em `localhost`.
1. Extraia estes arquivos.
2. Abra o terminal na pasta extraída e inicie um servidor local. Se tiver Python instalado, rode:
   ```bash
   python -m http.server 8000
   ```
3. Abra o navegador (Google Chrome ou Edge) e acesse: `http://localhost:8000`

### Opção 2: Hospedagem com HTTPS
A API WebUSB **não funciona** se você simplesmente der dois cliques no arquivo `index.html` (protocolo `file://`). Se for hospedar, use plataformas gratuitas com HTTPS (como GitHub Pages, Vercel ou Netlify).

## Requisitos
- Cabo USB conectado entre o PC/Dispositivo Android e o Nintendo Switch.
- Navegador baseado em Chromium (Google Chrome, Microsoft Edge, Opera). *O Firefox não suporta WebUSB e o Safari também não.*
- Switch rodando a versão modificada do sysmodule (SwitchCast/SysDVR) no modo USB.
