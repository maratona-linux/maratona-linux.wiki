## Quando devo executar o `boca-auth-runs`?

O `boca-auth-runs` deve ser executado no primeiro boot de uma máquina recém instalada (primeiro boot de um pendrive). Na versão mais recente da imagem, isso é automático no primeiro boot, e o script não precisa ser executado nunca.

## Quantas vezes preciso executar o `boca-auth-runs`?

Apenas uma vez. O `boca-auth-runs` deve ser executado uma vez para cada máquina. Ou seja, cada pendrive instalado, ou cada máquina virtual devem ter uma execução própria do comando no primeiro boot.

## Quando executo o `boca-auth-runs` recebo "Could not connect to the server"

Esta mensagem aparece quando a sua rede está com algum problema, ou quando a rede não atende os requisitos descritos [[AQUI|O que a sede deve preparar?]].

## Depois do warmup devo executar o `boca-auth-runs`?

Não! Após o warmup somente o comando `clean-icpc-on-reboot`, conforme descrito [[AQUI|O que fazer depois do warmup?]]

## Mais de um time pode utilizar a mesma máquina?

Não! Cada time pode utilizar uma única máquina e esta não deve ser trocada. Múltiplos times submetendo de uma mesma máquina será caracterizado como fraude.

## Depois do warmup os lugares dos times podem ser modificados?

As máquinas podem ser utilizadas por somente uma única equipe. Depois de um time ter feito submissão em uma máquina (mesmo durante o warmup) ela (a máquina) ficará atrelada ao time, não podendo haver mudanças.