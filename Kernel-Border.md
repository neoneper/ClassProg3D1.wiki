# DETECTANDO BORDAS COM A CONVOLUÇÃO DE KERNEL

> Inicializando objeto que me permite trabalhar com convolução e efeitos visuais na imagem origem:

`BufferedImageOperation imageOperation = new BufferedImageOperation();`

> Carregando imagem para manipulação:

`BufferedImage inImage = ImageIO.read(new File( "metroid.jpg"));`

> Criando imagem e aplicando kernel de borda Prewitt:

`BufferedImage outImage =  imageOperation.Convolve(inImage, BufferedImageOperationType.PREWITT);`

> Salvando nova Imagem:

`ImageIO.write(outImage, "jpg",new File("metroid_laplace_d.jpg"));`

Observe na imagem abaixo todos os metodos até o momento de detecção de bordas disponíveis para o metodo Convolve.

![](https://docs.google.com/uc?id=1SnpUkruPrkCswqtn9nhwznQIwM8rZTWD)