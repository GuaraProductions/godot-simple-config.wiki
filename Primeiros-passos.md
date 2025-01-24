# Seja bem vindo ao Godot Simple Config

O primeiro passo para usar o plugin é entender como funciona o autoload **GameConfig**. Ele pode ser encontrado em ```res://addons/godot-simple-config/GameConfig/GameConfig.tscn```

## GameConfig, ConfigManager e AbstractConfig

![image](https://github.com/user-attachments/assets/fab1ae6d-b702-411f-827c-f85adbaaeb39)

O GameConfig é um node que gerencia o processo de salvar, carregar e acessar as configurações do seu projeto. Ele acessa as configurações com a ajuda de vários nodes do tipo "ConfigManager", que você consegue ver na imagem acima. Da mesma forma, cada "ConfigManager" também possui varios nodes do tipo "AbstractConfig".

![image](https://github.com/user-attachments/assets/a150b6b4-834a-4359-a74d-15a62e51576d)

Cada "AbstractConfig" pode ser usado para representar uma configuração qualquer, que ao ser encaixado em "ConfigManager" já está pronto para uso. Várias configurações já estão prontas para utilização, sem muita interferência da sua parte. O resto que esse plugin não oferecer, basta extender a classe "AbstractConfig", criar o seu comportamento customizado, e então adicionar ao "ConfigManager".

>Se nenhuma das categorias te satisfazer, você também pode criar sua própria categoria dentro das configurações, basta adicionar um novo "ConfigManager" e tudo já estará funcionando de padrão.

## Configurando a sua cena de opções.

Como dito anteriormente, a maior parte da configuração desse plugin já está funcionando desde o início. A ideia é trazer um conteúdo que já está pronto desde o começo para uso. O importante agora é entender como integrar no seu jogo. 

Alguns componentes já estão prontos para uso, não só de telas prontas, mas também campos do tipo **Control** que existem para sincronizar com as configurações que vem de padrão no plugin. Mas neste início, vamos começar do zero, criando uma interface de opções desde o primeiro node, e tudo que for componente pronto, eu irei citar ao longo do processo.

### Criando a interface

Vamos primeiro criar uma cena de UI, a configuração pode ser visto na imagem abaixo. O básico que precisamos entender é o uso do **TabContainer** para incluir várias abas, e cada aba é um representa um conjunto de configurações. Cada configuração é organizada em campos dentro de um **GridContainer**. Por fim, na parte inferior, temos botões para aplicar as configurações.

[Colocar imagem aqui]

(criar o campo de vsync)

(acessar o campo do vsync e atualizar na configuração)

(field sync)

(field callable e opcoes de resolucao)

(field signal)

