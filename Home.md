# Sistemas Computacionais da Maratona de Programação

A primeira fase da Maratona de Programação, no Brasil, acontece de forma
centralizada, i.e, os servidores que controlam as submissões dos códigos dos
times acontecem em um único servidor controlado pela organização geral da
competição.

O sistema de correção centralizada traz algumas particularidades ao sistema
como um todo, e são elas:
  - todas as sedes iniciam pontualmente no mesmo horário (geralmente às
    14h00 BRT);
  - o amiente computacional da equipes será sempre com o mesmo sistema, o
    Maratona Linux;

## O que a sede deve preparar?

Com a correção centralizada o ambiente da sede fica mais simples de se
configurar, mas mesmo assim requer configurações.


### Computadores

A sede deverá configurar:
  - 1 computador por equipe com o sistema Maratona Linux;
  - alguns computadores reservas para caso de falhas (fontes queimam,
    monitores pifam...);
  - 1 computador com impressora configurada (sem o maratona linux)

### Internet

Os computadores dos competidores devem ter acesso à internet por meio de uma
conexão roteada por NAT ou IP público com ipv4.

Redes que saiam por proxy ou por algum ambiente de autenticação, não são
suportados. Pedimos para que a sede converse com a equipe técnica da rede
para que funcione esses requisitos.

Para o ano de 2018 as máquinas devem ter acesso irrestrito para os seguintes
endereços:

```
bombonera.org has address 50.116.19.221
dude.bombonera.org has address 45.33.120.195
global.bombonera.org has address 45.33.4.182
guy.bombonera.org has address 198.58.113.48
```


## Iniciando o Maratona Linux

O Maratona Linux é a distribuição linux oficial utilizada na Maratona de
Programação do Brasil.

A utilização do Maratona Linux é obrigatória em todas as sedes do Brasil.
Neste sistema existem mecanismos que tentam garantir as mesmas condições
para todos times.

### Instalação

O Maratona Linux pode ser iniciado de diversas formas, dentre elas:
  - Máquina Virtual por Virtual Box
  - Boot por Pendrive de 8GB

O download e a explicação de cada arquivo estão no link:
  https://sourceforge.net/projects/maratona-linux-images/files/2018-09-04/

## Computadores dos times

Cada computador de time deve estar operando com o Maratona Linux em qualquer
modalidade prevista na seção anterior.

### Habilitando o computador para submissão

Os computadores dos times devem ser habilitados para a submissão de "runs"
(termo usado para o código que será julgado pela equipe de juízes).
Habilitar o computador é uma operação importante e exige uma senha
__secreta__, que nenhum time deverá conhecer.

Os computadores podem ser habilitados para submissão antes da competição,
recomenda-se fazer essa operação poucos dias antes da maratona. E cada
computador deve ser habilitado somente uma vez, a não ser que a equipe de
sistemas da maratona solicite uma nova execução.

Para habilitar o computador para submissão deve ser seguido os seguintes
passos:

+ Primeiramente faça login como usuário `sede-admin`
  - a senha é `sede-admin`
  - Note que o Maratona Linux obrigará você a trocar a senha, escolha uma
    senha que seja difícil de se advinhar

+ Assim que o login for feito, abra um terminal e execute o comando:

```
sudo boca-auth-runs USUARIOSEDE
```
  - O "USUARIOSEDE" deve ser substituído pelo usuário de sua sede, este
    usuário foi enviado ao diretor de sua sede
  - O comando solicitará a senha da sede, esta foi enviada ao diretor de sua
    sede

+ Se o comando retornar que a operação foi feita com sucesso, então,
  **pronto** este computador foi habilitado a permitir submissões pelo time.

### Usuário `icpc`

Os times deverão ter acesso somente ao usuário `icpc`, o login pode ser
feito com o usuário e senha `icpc` na tela de login do Maratona Linux.

Dentro do usuário
