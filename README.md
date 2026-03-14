Projeto: Comunicação Segura com RSA em Python

Este projeto demonstra a implementação prática de criptografia assimétrica utilizando o algoritmo RSA para troca segura de mensagens entre dois computadores numa rede local.

O sistema é composto por dois programas principais:
	•	Sender – responsável por encriptar a mensagem usando a chave pública do receptor e enviá-la pela rede.
	•	Receiver – responsável por gerar o par de chaves RSA, receber a mensagem encriptada e desencriptá-la usando a chave privada.

A comunicação é feita utilizando sockets em Python, simulando uma troca segura de dados entre dois dispositivos.

Funcionalidades
	•	Geração automática de chaves RSA
	•	Encriptação de mensagens usando chave pública
	•	Desencriptação usando chave privada
	•	Comunicação entre dois computadores na mesma rede
	•	Implementação simples para fins educativos

Tecnologias utilizadas
	•	Python
	•	Socket Programming
	•	RSA Cryptography
	•	PyCryptodome
