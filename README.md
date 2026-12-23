# Quest Janelas

Painel de apps estilo Meta Quest, só a janela de apps, com várias janelas flutuando sobre a câmera do celular. Funciona como um pequeno VR: com o giroscópio ligado, as janelas ficam paradas no ambiente e você gira o celular para olhar ao redor.

Apps incluídos: Relógio, Notas, Calculadora, Cronômetro, Rabisco, Navegador e Ajustes.

## Passo a passo pelo celular (sem computador)

Use o Chrome. Se a página do GitHub aparecer em formato de app, toque nos três pontinhos do Chrome e marque "Versão para computador".

### 1. Criar o repositório
1. Entre em github.com e faça login (ou crie a conta).
2. Toque no **+** no topo e em **New repository**.
3. Nome: `quest-janelas`. Marque **Public**.
4. Marque **Add a README file** e toque em **Create repository**.

### 2. Enviar os arquivos
1. Dentro do repositório, toque em **Add file** e depois **Upload files**.
2. Escolha o arquivo `index.html` (o nome precisa ser exatamente esse).
3. Toque em **Commit changes**.

### 3. Ligar o GitHub Pages (gera o link com HTTPS, necessário para a câmera)
1. Vá em **Settings** do repositório.
2. No menu, toque em **Pages**.
3. Em **Source**, escolha **Deploy from a branch**.
4. Em **Branch**, escolha `main` e a pasta `/ (root)`. Toque em **Save**.
5. Espere cerca de 1 a 2 minutos e atualize a página. Vai aparecer o link:
   `https://SEU-USUARIO.github.io/quest-janelas/`

### 4. Usar
1. Abra o link no Chrome.
2. Toque em **Entrar com a câmera** e permita o acesso à câmera.
3. Abra o menu de apps (primeiro botão da barra de baixo) e abra quantas janelas quiser.
4. Em **Ajustes**, ligue **Janelas fixas no espaço** para o efeito VR e permita os sensores de movimento.

### 5. Deixar como app na tela inicial
No Chrome, toque nos três pontinhos e em **Adicionar à tela inicial**.

## Pinça com as mãos
1. Entre com a câmera ligada.
2. Toque no botão da mão, na barra de baixo. Na primeira vez ele baixa o reconhecimento de mãos (precisa de internet, leva alguns segundos).
3. Mostre a mão para a câmera. Ela aparece desenhada por cima da imagem, com contorno azul brilhante, ossos e pontas dos dedos, como no Quest. Entre o polegar e o indicador aparece um círculo.
4. Junte o polegar e o indicador (pinça) para pegar:
   - na barra ou no fundo de uma janela, para arrastar;
   - no canto inferior direito, para redimensionar;
   - num botão ou ícone, para tocar.
5. Abra os dedos para soltar.

Os movimentos são suavizados, e a detecção ignora formas que não parecem mãos.

As mãos se movem por toda a tela, inclusive nos cantos e na área livre embaixo das janelas.

Dica: para um efeito mais parecido com VR, use o celular deitado (horizontal) e em tela cheia. As janelas ficam lado a lado na faixa de cima, como no Quest.

Dica: deixe a mão inteira visível, com boa luz. Em celulares mais simples a leitura pode ficar mais lenta.

## Apps do celular
A categoria **Celular** tem atalhos para apps comuns (WhatsApp, YouTube, Instagram, TikTok, Free Fire e outros). Eles abrem o app de verdade, fora desta página, e precisam de um toque com o dedo (a pinça não consegue abrir apps do celular).

Uma página da internet não consegue listar todos os apps instalados. Para incluir outro app, abra **Adicionar app**, digite o nome e o pacote (o texto depois de `id=` no endereço do app na Play Store).

## Distância das janelas
Em **Ajustes**, o controle **Distância das janelas** deixa as janelas mais longe e menores, como os painéis do Quest. As janelas das laterais ficam levemente inclinadas, em arco.

## Controles
- Arrastar a janela: segure a barra do topo.
- Redimensionar: arraste o canto inferior direito.
- Minimizar e fechar: botões no canto superior direito da janela.
- Recentralizar: botão de mira na barra de baixo.

## Problemas comuns
- **Câmera não abre:** use o link `https://...github.io`, não o arquivo baixado. Confira a permissão do site no Chrome.
- **Janelas não acompanham o giro:** ligue a opção nos Ajustes e permita os sensores.
- **Navegador interno não abre um site:** alguns sites bloqueiam abrir dentro de janelas.
