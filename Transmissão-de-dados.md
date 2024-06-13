# Descrição
Após o desenvolvimento do MVP no primeiro bimestre, foi requisitado que para o segundo bimestre nós transmitissemos os dados de uma tela a outra através de novos comandos. Dentro de nossa aplicação, optamos que essa "passagem" de dados fosse feita através do widget Drawer, mais especificamente a propriedade DrawerHeader, que se trata do "cabeçalho" do menu lateral anexado em nosso aplicativo. Onde usando a classe Usuario, que recebe o valor de email (sem validação, por enquanto), e o passa de forma não nula dentro do parâmetro definido até então.

## Novas Telas
Para que a passagem de dados pudesse ser feita de forma eficiente, foram introduzidas duas novas telas, sendo a de cadastro e a de login. Elas funcionam como um receptor para os dados a serem enviados para a tela seguinte, que seria a de feed/principal.
 
```Abaixo uma demonstração de ambas as telas (que não foram incluídas no design original) junto a tela da passagem de dados funcionando:```


![Telas Novas](https://github.com/barbsvit/HIDDEN-PLACES/blob/main/MVP/Telas%20Novas%20(2).png)

``` E mais abaixo, um vídeo do funcionamento da passagem de dados:```
[Vídeo das Telas funcionando](https://github.com/barbsvit/HIDDEN-PLACES/blob/main/2024-06-13%2020-45-15.mkv)