## O pendrive com o Maratona Linux pode ser removido do computador?

Sim. Depois que as mensagens do kernel começarem a aparecer o pendrive pode ser removido do computador.

## Quantos pendrives com o Maratona Linux devem ser gravados?

Com apenas **1** pendrive é possível iniciar todas as máquinas de um laboratório, no entanto, quanto mais pendrives e maior a equipe mais rápido o laboratório será inicializado.

Em testes internos gravamos 6 pendrives para inicializar 80 computadores com uma equipe de 6 pessoas (1 pendrive por pessoa).

## É possível rodar o Maratona Linux em Máquina Virtual?

**Não**. Desde 2019 todas as máquinas deverão ser inicializadas no metal, essencialmente por motivos de segurança.

## O que é necessário para rodar o Maratona Linux?

 - Um computador com suporte a **BOOT UEFI** ou **BIOS** (legacy em algumas bios)
 - Opção *secure boot* deve ser **desabilitada**
 - No mínimo 8GB de ram
 - No mínimo 20GB de espaço livre no disco
 - Conexão de **rede cabeada**
 - Acesso à internet ipv4 seja por um **IP público** ou **NAT**

## O Maratona Linux modifica, de alguma forma, o sistema já instalado no computador?

Não. O Maratona Linux não modifica nenhum arquivo do sistema já instalado no computador. O único uso do disco do computador é para um cache rápido (mais rápido que pendrive e internet) do sistema de arquivos.

## O computador da Universidade possui somente Windows instalado, ainda é possível utilizar o Maratona Linux?

Sim. O Maratona Linux procura por partições que possuam ao menos 20GB de espaço livre e ocupa uma pequena porção desse disco para guardar o sistema de arquivos do sistema da Maratona.

## O MaratonaLinux não inicia informando que o Windows não foi desligado completamente

O windows 10 possui uma funcionalidade de *fast boot* em que ele nunca desliga o windows, apenas faz a hibernação do sistema. Quando ele hiberna o sistema de arquivos fica em um estado que não pode ser modificado e para isso o windows deve ser desligado completamente.

Para desligar o Windows completamente, siga o seguintes passos:
 - Inicie o computador no Windows
 - Abra um "Command Prompt" em modo Administrativo
 - execute o comando abaixo:
```
shutdown /s /f /t 0
```

Mais informações no site:
https://www.isumsoft.com/windows-10/2-ways-to-perform-a-full-shutdown.html

### Desabilitando o modo de hibernação do Windows
- Inicie o computador no Windows
- Abra um "Command Prompt" em modo administrativo
- execute o comando abaixo:
```
powercfg.exe /hibernate off
```

Veja as orientações na página da Microsoft: https://learn.microsoft.com/en-us/troubleshoot/windows-client/deployment/disable-and-re-enable-hibernation