# COMO TROCAR A PALETA DE CORES DA MINHA IMAGEM?

Primeiramente é necessário ter uma lista contendo todas cores em Hexadecimal que você deseja utilizar para a substituição. Para este exemplo a seguinte paleta foi utilizada:

 public static int[] pallete48 = {  //pinterest

            0xD2E3F5, 0x2F401E, 0x3E0A11, 0x4B3316, 0xA5BDE5, 0x87A063,
            0x679327, 0x3A1B0F, 0x928EB1, 0xBFE8AC, 0xA4DA65, 0x5A3810,
            0x47506D, 0x98E0E8, 0x989721, 0x8E762C, 0x0B205C, 0x55BEd7,
            0xB8B366, 0xD8C077, 0x134D9C, 0x2A6E81, 0xE1EAB6, 0xF0DEA6,
            0xFFF3D0, 0x610A0A, 0x7D000E, 0x45164B, 0xFFFCCC, 0x6B330F,
            0x990515, 0x250D3B, 0xB24801, 0x8B4517, 0xE0082D, 0x50105A,

            0xFFF991, 0xB96934, 0xC44483, 0x8E2585, 0xDF5900, 0xF8A757,
            0xC44483, 0xD877CF, 0xFFEF00, 0xDF7800, 0xF847CE, 0xF0A6E8
    };

Tenha em mente que a substituição de cores da imagem original sera feita baseada na cor mais próxima da paleta.
Abaixo exemplo de como finalizar sua imagem:

> Inicializando objeto que me permite trabalhar com convolução e efeitos visuais na imagem origem:

`BufferedImageOperation imageOperation = new BufferedImageOperation();`

> Imagem carregada para manipulação das cores:

`BufferedImage loadedImage = ImageIO.read(new File("puppy.jpg"));`

> Imagem de saida contendo as cores modificadas pela palleta especificada:

`BufferedImage outImage = imageOperation.ChangeColorPallet(loadedImage, pallete48);`

> Salvando Imagem:

`ImageIO.write(outImage, "jpg", new File("puppy2.jpg"));`

![](https://docs.google.com/uc?id=1bRwnf6KnkCWMrYgakZf1plA_DHMlqTp_)

[Clique aqui para ver o script demonstração:](https://github.com/neoneper/ClassProg3D1/blob/master/src/br/pucpr/atividade1/Atividade1.java)
