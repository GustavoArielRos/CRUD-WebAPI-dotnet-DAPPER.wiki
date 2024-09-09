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

# Models

## ResponseModel

![image](https://github.com/user-attachments/assets/c4ec1879-c8cf-4280-a92b-e9c2d975af1e)


## Usuario

![image](https://github.com/user-attachments/assets/8be95928-72c1-4ec2-80fe-34068bca6dfc)

# Services

## IUsuarioInterface

![image](https://github.com/user-attachments/assets/19fc56fb-f408-42b5-a056-55a56a8249bd)


## UsuarioService

![image](https://github.com/user-attachments/assets/f133ec50-9da4-44a4-a84a-7dc71dfbecbf)

![image](https://github.com/user-attachments/assets/1b8cb211-80c0-47d9-974f-3ddea0602fb2)

![image](https://github.com/user-attachments/assets/a7da673b-450f-4221-9cf4-959119b0ac46)

![image](https://github.com/user-attachments/assets/f5c40247-62e1-4f82-ba9c-967fa8edc43a)

![image](https://github.com/user-attachments/assets/dedd0821-2e34-4e00-ab6a-bc5ba72a3432)

![image](https://github.com/user-attachments/assets/789b1ab5-2cf9-4b43-8e83-bf882c36103f)

![image](https://github.com/user-attachments/assets/4480f4fb-a99c-4d27-9364-5622067054e6)

![image](https://github.com/user-attachments/assets/f826a659-020a-467d-ae48-1dbfff3e72fa)

![image](https://github.com/user-attachments/assets/f1ae7912-d364-45aa-9f02-3ea55c6c7447)


# Profiles

* permitindo o mapeamento 

![image](https://github.com/user-attachments/assets/a72efb17-e7fc-4b08-ac42-ac459e946249)

# Dto

## UsuarioCriarDto

![image](https://github.com/user-attachments/assets/70d7bd6e-96aa-4459-b1b6-c634a42853f1)

## UsuarioEditarDto

![image](https://github.com/user-attachments/assets/f3a5e180-b5b8-4489-a2b7-663355fbdf81)

## UsuarioListarDto

![image](https://github.com/user-attachments/assets/29f3e20f-fd89-4fbf-b2a7-7961ea9e86e3)

# Controllers

![image](https://github.com/user-attachments/assets/022285b3-f066-45d1-8312-adec0d996621)

![image](https://github.com/user-attachments/assets/fa15e87d-346c-43c1-ac5d-892a4dcd6f39)

![image](https://github.com/user-attachments/assets/75f1a9d9-3700-4040-975e-193505af40b4)

![image](https://github.com/user-attachments/assets/5cede43f-541b-4ee8-a7b4-e4379ba3a27c)

![image](https://github.com/user-attachments/assets/f07ccedf-bf90-4b64-bc6e-7bc3fd399fa3)

![image](https://github.com/user-attachments/assets/ef4ee872-c577-4c5f-8e65-302e15f47a98)

# Program

![image](https://github.com/user-attachments/assets/3966d57f-117e-43cf-837e-7337ded45d52)


