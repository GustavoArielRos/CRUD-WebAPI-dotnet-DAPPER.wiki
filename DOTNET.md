# Usuario (Models)

# ResponseModel (Models)

* serve para melhorar a consulta do endpoint da API

# Conexão (Serviço-Interface-Controlador)

* bom agora vai ser um pouco mais complexo, pois o dado vai ter seu serviço, interface e controlador
* no caso o controlador é um controller API
* no caso da interface é o do tipo Interface , não é uma classe comum
* o serviço implementa a interface logo o serviço tem OBRIGATORIAMENTE ter todos os métodos existentes na interface
* a comunicação é essa (o controle implementa a interface e pede para ela determinados métodos,a interface verifica o método solicitado e pede a implementação para o serviço, o serviço vai implementar a vai dar um retorno e esse retorno volta para o controle)
* controle(pede para interface um método) --> interface(pede para o serviço a implementação desse método) -->Serviço(retorna o valor que foi retornado de toda implementação para o controle) esse é o ciclo

# Program.cs

* criar um serviço que faz a conexão, IUsuarioInterface esta conectado com o UsuarioService

# IUsuarioInterface

* método assícrono o retorno é uma task
* dto, nos ajuda na transferência de dados
* geralmente o dto é usado para retornar dados para visualização

# UsuarioService

* preciso instalar algunas pacotes(Dapper,System.Data.SqlClient,AutoMapper)

# DAPPER

* a ideia é ao invés de usar as query no sql a gente usa no proprio código do aspnet
* ele não possui migration como entity framework

# appsettings 

* aqui a gente faz a string de conexão

# ProfileAutoMapper

