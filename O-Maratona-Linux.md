O Maratona Linux é a distribuição linux oficial utilizada na Maratona de
Programação do Brasil.

A utilização do Maratona Linux é obrigatória em todas as sedes do Brasil.
Neste sistema existem mecanismos que tentam garantir as mesmas condições
para todos times.

## Instalação

O Maratona Linux 2023 funciona somente no metal, ou seja, não há suporte para uso virtualizado.                                                                                                                                                                                          

### Gerando o Pendrive Maratona Linux                                                                                                                                                                

 - Faça download da imagem de boot utilizando o link enviado para o responsável pelos sistemas da sede;
   - O e-mail será enviado no dia 25 de agosto de 2023
 - Descompacte o arquivo da imagem;
 - Grave o arquivo em um pendrive (todos os dados do pendrive serão
   perdidos), com o comando:

```
dd if=bootimg-ml.raw of=/dev/sdX status=progress; sync
```
  
 - substitua o X pela letra que representa o seu pendrive no sistema
   - Existe uma ferramenta chamada [[etcher]] que faz a gravação de forma mais simples para quem não está habituado em utilizar o comando `dd`

### Iniciando uma máquina com o Maratona Linux                                                                                                                                                       

#### Agora que você já possui um pendrive com o ambiente vai precisar de:
 - O sistema DEVE, obrigatoriamente, iniciar direto no metal, ou seja,
   virtuais NÃO SÃO SUPORTADAS;
 - Tenha certeza de que existe ao menos 1 partição com no mínimo 20GB
   disponíveis;
   - podendo ser partições `ext4` ou `ntfs`
 - Um computador com suporte a UEFI, e que tenha a opção *'Secure Boot'*
   desabilitada na BIOS;
 - O computador deve estar conectado por um cabo de rede e deve ser capaz de
   receber um IP por DHCP;

#### Para iniciar:
 - Desligue o computador, caso o computador esteja com Windows 10, você
   deverá desligar o computador segurando a tecla *shift*, assim o windows
   fará o desligamento completo (*full shutdown*);
 - Ligue o computador e faça ele iniciar pelo Pendrive (geralmente apertando
   F12 ou F9 a bios abre uma tela de opções de inicialização);
 - A tela de grub do Maratona Linux deve abrir, e você deve escolher a
   primeira opção:
    - "**Maratona Linux NutellaBoot - Default**"
 - O sistema fará uma busca pelos discos disponíveis e fará o download do
   resto do sistema;
 - O pendrive poderá ser removido do computador assim em que as mensagens do
   kernel estiverem correndo na tela


### Deploy em várias máquinas de laboratório                                                                                                                                                         

Uma sede com diversos computadores poderá ter problemas em instalar o ambiente
em todos os computadores, já que a maior parte deve ser baixada
posteriormente, para isso o sistema possui uma opção de *SEED*, para utilizar
esta opção:

 - Abra a página de configuração, configureitor, cujo link foi enviado por e-mail, e marque a opção "SEED IMAGE";
 - Inicie um computador com o pendrive do Maratona Linux normalmente;
   - Aguarde até que este computador faça o download de todos os arquivos
 - Inicie os outros computadores normalmente
   - Assim que mais computadores tiverem os arquivos eles se tornarão SEEDE
 - Para sair do modo *SeedImage*, você deverá pressionar a tecla '**q**' e em
   seguida deverá ver a mensagem 'removed' e o computador irá reiniciar automaticamente
 - Quando terminar o deploy você pode desligar na página de configuração a opção "SEED IMAGE"
