## Submissão

Execute em um terminal o comando:
```
boca-submit-run USUARIOTIME SENHATIME PROBLEMA LINGUAGEM ARQUIVOFONTE
```

USUARIOTIME e SENHATIME login e senha do seu time
PROBLEMA refere-se a letra do problema que será feita a submissão (e.g. A, B, C, etc).
LINGUAGEM é a linguagem (a lista de linguagens válidas aparece na tela da equipe no firefox dentro do BOCA).
ARQUIVOFONTE é o arquivo fonte da solução. O nome do arquivo fonte não deve conter espaços (e alguns caracteres especiais, por exemplo aspas, cifrão, barras, também não são aceitos).

Se você executar o comando sem os parâmetros ele explicará na tela como deve
ser feito a passagem de parâmetros.

Exemplo para submeter o código `carroagem.cpp`, do problema C, do time `teamtete01` e senha `Fgi57`:
```Bash
boca-submit-run teamtete01 Fgi57 C C++11 carroagem.cpp
```
  - certifique-se de que está no mesmo diretório em que o código `carroagem.cpp` se encontra, ou passe o caminho completo do arquivo.
  - no caso de haver internet, a submissão será imediatamente enviada ao servidor e uma confirmação é recebida do envio. No caso de uma queda temporária da internet, a submissão será colocada em uma fila, que é enviada ao servidor assim que a internet estiver disponível.