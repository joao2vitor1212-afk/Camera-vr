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

## Controles
- Arrastar a janela: segure a barra do topo.
- Redimensionar: arraste o canto inferior direito.
- Minimizar e fechar: botões no canto superior direito da janela.
- Recentralizar: botão de mira na barra de baixo.

## Problemas comuns
- **Câmera não abre:** use o link `https://...github.io`, não o arquivo baixado. Confira a permissão do site no Chrome.
- **Janelas não acompanham o giro:** ligue a opção nos Ajustes e permita os sensores.
- **Navegador interno não abre um site:** alguns sites bloqueiam abrir dentro de janelas.
