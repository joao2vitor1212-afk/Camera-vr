# Camera VR (estilo Meta Quest 3)

Um app web que transforma o celular em um "óculos" de realidade mista: a **câmera** vira o fundo e a **Biblioteca** do Quest (com várias janelas) flutua ao seu redor, em **360 graus**.

## Como usar
1. Abra `https://joao2vitor1212-afk.github.io/Camera-vr/` no Chrome do celular.
2. Escolha uma entrada:
   - **Entrar com câmera**: passthrough, a câmera traseira como fundo.
   - **Modo VR**: igual, em tela cheia e deitado.
   - **Sem câmera**: ambiente virtual (céu, montanhas e chão em grade).
3. Gire o celular (giroscópio) para olhar em volta. Se o celular não tem giroscópio, o app usa a câmera para sentir o movimento (precisa de boa luz e de um ambiente com detalhes). Também dá para arrastar o fundo com o dedo.
4. Toque nos apps da **Biblioteca** para abrir janelas. Arraste a pílula embaixo da janela para mover e o canto para redimensionar.

## Mãos (pinça)
Ligue o botão da mão na barra de baixo. O app reconhece as duas mãos com a câmera (MediaPipe):
- Junte polegar e indicador para **pegar** janela, botão ou canto.
- Pinça com as duas mãos na mesma janela muda o tamanho.
- Botão **≡** (pulso esquerdo) abre os Ajustes. Botão **∞** (pulso direito) traz a Biblioteca. Toque duplo no **∞** esconde ou mostra todas as janelas.
- Estilo das mãos: contorno azul (passthrough) ou mãos virtuais.

## Apps
Relógio, Notas, Calculadora, Cronômetro, Vídeos e Fotos (arquivos do celular), YouTube (por link), Câmera, Rabisco, Navegador e Ajustes, mais atalhos para apps do celular (WhatsApp, Instagram, Free Fire, Spotify e outros).

## Jogos
Na Biblioteca, categoria **Jogos**: Cobrinha, Pássaro, Jogo da Velha, Memória, Tijolos, 2048 e Corredor. Rodam dentro do app, sem instalar nada, e têm botões grandes que também funcionam com a pinça.

## Fluidez (FPS)
A tela e as mãos são desenhadas na taxa máxima da tela do celular (até 120 fps). O sensor de movimento pede 120 Hz ao Chrome. A detecção das mãos roda a cada quadro da câmera (a câmera pede 60 fps) e o app prevê o movimento entre quadros. Ligue **Mostrar FPS** em Ajustes para ver os números reais.

## Limites
- Um site não consegue listar nem embutir os apps instalados; os atalhos abrem o app em tela cheia.
- Não há modo estéreo (dois olhos / Cardboard) nem a fileira deslocada da Biblioteca.
- Mexa na distância e na transparência em Ajustes.
