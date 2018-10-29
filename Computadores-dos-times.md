Cada computador de time deve estar operando com o Maratona Linux em qualquer
modalidade prevista na seção anterior.

## Habilitando o computador para submissão

Os computadores dos times devem ser habilitados para a submissão de "runs"
(termo usado para o código que será julgado pela equipe de juízes).
Habilitar o computador é uma operação importante e exige uma senha
__secreta__, que nenhum time deverá conhecer. Tal senha não é usada
para mais nada e deve permanecer secreta. **Na versão mais recente da**
**imagem linux (Maratona-Linux-20181025.ova), a autenticação é feita**
**durante o primeiro boot, e não é necessária depois. Portanto, se**
**você está usando tal versão mais recente, por favor ignore os passos**
**descritos abaixo para autenticar o computador.**

Os computadores podem ser habilitados para submissão antes da competição,
recomenda-se fazer essa operação poucos dias antes da maratona. E cada
computador deve ser habilitado somente uma vez, a não ser que a equipe de
sistemas da maratona solicite uma nova execução.

Para habilitar o computador para submissão deve ser seguido os seguintes
passos:

+ Primeiramente faça login como usuário `sede-admin`
  - a senha é `sede-admin`
  - Note que o Maratona Linux obrigará você a trocar a senha, escolha uma
    senha que seja difícil de se advinhar e **nunca** a divulgue para os times.

+ Assim que o login for feito, abra um terminal e execute o comando:

```
sudo boca-auth-runs USUARIOSEDE
```
  - O "USUARIOSEDE" deve ser substituído pelo usuário de sua sede, este
    usuário foi enviado ao diretor de sua sede
  - O comando solicitará a senha da sede, esta foi enviada ao diretor de sua
    sede - mantenha tal senha secreta até mesmo depois do fim da competição.

+ Se o comando retornar que a operação foi feita com sucesso, então,
  **pronto** este computador foi habilitado a permitir submissões pelo time.
  Você deve deslogar do usuário privilegiado `sede-admin`.

### Quantas vezes vou executar o boca-auth-runs?

 - Uma vez em cada máquina;
 - Recomendamos que seja executado alguns dias antes da competição

## Usuário `icpc`

Os times deverão ter acesso somente ao usuário `icpc`, o login pode ser
feito com o usuário e senha `icpc` na tela de login do Maratona Linux.
