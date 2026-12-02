Vinícius Simones, SENAI DEV SISTEMAS NOTURNO

Este sistema é um almoxarifado de controle de estoque.

Pastas:
- produtos/ - as classes de produto e almoxarifado
- usuarios/ - papéis, usuário e controle de acesso (login com token)
- solicitacoes/ - a solicitação de compra, com itens, status e histórico
- testes/ - os testes de cada parte do sistema
`& 'C:\Users\vinicius_simones\.local\bin\python3.15.exe' -m testes.teste_almoxarifado`

`& 'C:\Users\vinicius_simones\.local\bin\python3.15.exe'  -m pip install -r requirements.txt

& 'C:\Users\vinicius_simones\.local\bin\python3.15.exe' -m testes.teste_controle_acesso

& 'C:\Users\vinicius_simones\.local\bin\python3.15.exe' -m testes.teste_solicitacao

& 'C:\Users\vinicius_simones\.local\bin\python3.15.exe' -m pip install -r requ\