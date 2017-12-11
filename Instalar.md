Instalação

# Raspberry Pi
1. Inicie inserindo a imagem no Cartão SD do Raspberry Pi:
 - Baixe a versão mais recente do Raspbian via raspberrypi.org. Use os métodos recomendados para a gravação da imagem
no cartão SD.
 - Ligue a energia, o monitor/TV, teclado e mouse. Execute os passos padrões da imagem expandindo o sistema de arquivos.
 - Conecte-o na internet para o download do bCNC.
2. Carregando o bCNC RPI!
os comandos devem ser executados no terminal com usuario "pi" e na ordem a seguir:
 - 1º passo - Atualizar o sistema:
```
 	sudo apt-get update
 	sudo apt-get upgrade
```
 - 2º - Instalar dependências:
```
 	sudo apt-get install git python-pygame python-serial xboxdrv
```
 - 3º - Baixar o bCNC:
```
 	cd ~
        git clone https://github.com/caioarruda/bCNC.git
        cd bCNC
```
3. Configurando o Joystick:
 - Execute no terminal e veja o menu: 
```
 	sudo ./configJoy
```
4. Executando o bCNC:
 - Execute no terminal:
```
 	sudo ./bCNC
```
