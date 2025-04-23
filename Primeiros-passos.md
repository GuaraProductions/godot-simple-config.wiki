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

![SceneTree1](https://github.com/user-attachments/assets/65f417a0-cf12-465b-a60a-398dd4eca77b)
![Palco1](https://github.com/user-attachments/assets/c2563b85-0c84-4621-9855-61422bc35b38)

Primeiro, vamos criar o campo do VSYNC. Tenha certeza que o **GridContainer** tenha o parâmetro **Columns** configurado para dois, e coloque em sequência um **Label**, Seguido de um **Checkbox**.

> O Godot disponibiliza mais opções de vsync, além de ligado e desligado, mas para esse exemplo, faremos algo mais simples

![Column](https://github.com/user-attachments/assets/2b421498-490a-4be9-a9f3-aad42e625f65)

![Palco2](https://github.com/user-attachments/assets/49245e39-0185-4b18-bc45-4a90857d43d1)
![SceneTree2](https://github.com/user-attachments/assets/605a5524-6e7a-4901-8960-ee4ba4bd27e0)


Adicionaremos um script ao nosso Vsync, para que toda vez que ele for acionado, a opção do Vsync seja de fato atualizada dentro da central de configurações. A forma mais simples de fazer isso, é sobreescrever o método **_toggled** e escrever o código abaixo:

```gdscript
func _toggled(toggled_on: bool) -> void:
	var new_vsync_value : int = DisplayServer.VSYNC_ENABLED \
	 if toggled_on \
	 else DisplayServer.VSYNC_DISABLED
	
	GameConfig.set_config("Video", "VSync", new_vsync_value, true)
```

A primeira parte ela é simples, você usa o novo valor do **Checkbox** para saber se o jogo irá ligar ou desligar o Vsync.

```gdscript
	var new_vsync_value : int = DisplayServer.VSYNC_ENABLED \
	 if toggled_on \
	 else DisplayServer.VSYNC_DISABLED
```

Agora falta explicar a chamada de função que fizemos no final, pois é uma função do plugin.

- GameConfig: É um Autoload que vimos anteriormente
- "set_config": É a função responsável em atribuir um novo valor para uma das nossas configurações

Os parâmetros dessa função em ordem são:

- O "Manager" na qual queremos enviar a instrução;
- A Configuração específica que queremos mudar
- O novo valor que queremos configurar.

Dessa forma, temos um node que configura o Vsync do nosso jogo, de forma simples e intuitiva.

Mas agora, e se quisermos sincronizar o valor do **Checkbox**? Isso é importante, porque toda vez que o nosso jogo for iniciado pela primeira vez, a cena precisa configurar esse valor. Felizmente temos um grupo de nodes que já fazem esse trabalho, que pertence a família "FielSync"

## Field Sync

Os **FieldSync** são nodes que nos ajudam a conectar ao **GameConfig** e sincronizar as modificações de qualquer configuração. Tudo que precisamos fazer para ele funcionar é:

- Adicionar o node como filho do **Checkbox** (ou seja qual node você quer atualizar)
- Colocar no inspetor qual propriedade sincronizar e como.
- Pronto as configurações serão sincronizadas.

Temos três possibilidades em como fazer sincronização.

## FieldSyncProperty

Sincroniza uma propriedade do node pai, basta especificar o **ConfigManager**, o nome da configuração e qual propriedade do pai deve ser sincronizada.

![image](https://github.com/user-attachments/assets/04db9bcf-af25-489f-aad9-e6ef47d8cda9)

Este node deve ser usado somente em nodes que a sincronização é um processo direto e não precisa de conversão. Caso contrário, os próximos nodes se tornam necessário.

## FieldSyncCallable

Sincronização da propriedade acontece após a chamada de uma função do node pai. Veja o node **WindowResolution** que usa essa funcionalidade, já que a sincronização dele é um processo que não pode ser feito diretamente sem conversões.

![image](https://github.com/user-attachments/assets/b2c1581f-2a78-4b2e-b63c-4ee185d9dcc6)

## FieldSyncSignal

Um sinal é chamado toda vez que uma propriedade do **GameConfig** é atualizada.

![image](https://github.com/user-attachments/assets/2196e927-9291-4410-8a3b-091e0867c302)

## Conclusão

Com isso, você aprendeu o 80% necessário para usar o plugin. Claro, existe mais coisas importantes para você aprender para poder usar esse plugin efetivamente, mas este tutorial é somente para te iniciar no plugin.

Qualquer dúvida, fique a vontade para mandar issues nesse repositório.

