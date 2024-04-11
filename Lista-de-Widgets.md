## IconButton
É um ícone impresso em um botão, que realiza uma ação ao ser pressionado. <br>
Os botões de ícone presentes na primeira tela:
- Perfil (Canto superior esquerdo)
- Menu (Canto superior direito)
- Curtida
- Repostar
- Comentário
- [Quando houver] Localização
- Adicionar

Os botões ícone na segunda tela (Tela de Perfil) são:
- Editar (Canto superior direito, próximo a foto do usuário)

Os botões de ícone na quarta tela (FAQ) são:
- Botão para baixo

### Seus principais parâmetros são:
- `Icon` Define o ícone que será exibido;
- `onPressed` Define a ação que o botão fará ao ser pressionado;
- `alignment` Define como o ícone será posicionado dentro do botão;
- `constraints` Restrições adicionais que podem ser adicionadas ao botão.

<br>

## TextButton
É um botão em forma de texto que executa uma ação ao ser pressionado.
Os botões de texto presentes em nossa aplicação estão na terceira tela (Configurações):
- As opções de áreas de configuração, são TextButtons

### Seus principais parâmetros são:
- `Enabled` Habilita o botão;
- `onPressed` Define a ação que o botão fará ao ser pressionado;
- `style` Customiza a aparência do botão.

> [!NOTE]
> Grande parte dos parâmetros dos botões são aplicáveis a outros botões de diferentes tipos.

<br>

## AppBar
É uma barra de ferramentas que comumente comporta outros widgets. Pode executar diversas ações, que são baseadas em seus filhos. <br>
- Ela esta presente em todas as telas da aplicação.

### Seus principais parâmetros são:
- `Action` Uma lista de widgets a serem exibidos em uma linha após o widget de título;
- `backgroundColor` Define a cor de fundo da AppBar;


<br>

## Container
O Container é uma área de contenção de elementos (filhos), que limita como os filhos devem se comportar dentro de sua limitações. O Container também <br>
pode ser customizado, como cor de fundo e até arredondamento de suas bordas. <br>
- Na tela principal temos as postagens como container, que contém Textos, Imagens e botões.
- Já na terceira tela (configurações) os containers estão presentes nas três áreas que podem ser acessadas, sendo elas Privacidade, Segurança e Preferências.

### Seus principais parâmetros são: 
- `Alignment` Define o posicionamento das crianças dentro do container;
- `Child` Define uma criança que será contida dentro de si;
- `Color` Define a cor de fundo do container;
- `Constraints` Restrições adicionais a serem aplicadas à criança.

<br>

## Imagem
É um widget que exibe uma imagem, que pode ser armazenada no próprio projeto ou até mesmo carregada a partir de uma URL. Podendo ser em diversos formatos, como, JPG, PNG, GIF e outros. <br>

Na primeira tela:
- [Quando houver] Nas postagens 

Na segunda tela (Tela de Perfil):
- Foto de Perfil

Na terceira tela (Tela de Configuração):
- Os icons ao lado ao lado de todas as escritas nas opções.

Na quarta tela (Tela de FAQ):
- No cabeçario do FAQ

Na AppBar, temos uma imagem no centro (logo do projeto)<br>

### Seus principais parâmetros são:

- `Image` Define a imagem que será mostrada;
- `Alignment` Define onde a imagem será posicionada de acordo com os limites;
- `Height` Exige que a imagem respeite a altura, caso não seja nulo;
- `Width` Exige que a imagem respeite a largura, caso não seja nulo.

<br>

## Text
O widget de Text exibe um texto no formato de string. O texto pode ser formatado de diversas formas, como por exemplo, a quebra de linhas, que é definida a partir das restrições de tamanho.<br>
- Temos textos em diversas partes do aplicativo, mas ele está presente em todas as telas. <br>

### Seus principais parâmetros são:

- `FontSize` Define o tamanho da fonte;
- `FontWeight` Define a espessura da fonte;
- `TextAlign` Define como o texto deve ser alinhado horizontalmente.