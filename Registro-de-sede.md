# Prova Técnica para registro de sede

## Introdução

Para você conseguir ser candidato a sede da Maratona de Programação, deverá entender os requisitos de sistemas computacionais para a sede.

Faça a leitura do [Manual do Diretor de sede](http://maratona.ime.usp.br/manual23.pdf). Para um resumo sobre todos os procedimentos computacionais da competição veja a WIKI que preparamos especialmente para isso [[Pt.Home]]

O resumo das necessidades computacionais são a garantia de que:
 - Os computadores façam `boot` por pendrive
 - Os computadores estejam conectados por CABO (wifi não é suportado)
 - O acesso à internet deve acontecer por IPv4 seja por IP público ou por NAT
   - proxy, ppp, 802.1x **não** são suportados
 - O IP deve ser atribuído ao computador por meio do DHCP
   - IP estático não é suportado
 - A sua sede deve prover um plano de backup para o acesso à internet caso o link principal falhe
 - O Maratona Linux deve ser executado no METAL, ou seja, virtuais não são permitidas

## Gerando a prova técnica

Para que você garanta o funcionamento do ambiente em sua sede, faça o teste abaixo:
 - Baixe a imagem do [Maratona Linux 2023](https://nutellaboot.naquadah.com.br/disks-extra/maratonalinux-bootdisk-brsersede.raw.gz)
 - Grave esta imagem em um pendrive utilizando o programa [ETCHER](https://www.balena.io/etcher/)
 - Inicie um computador pelo pendrive
  - esta imagem fará o download de vários arquivos essenciais e fará o boot do Maratona Linux
 - O sistema iniciará diretamente em um ambiente propício para a programação
 - Abra um terminal
 - Execute o comando: `quero-ser-sede <CIDADE>`
   - este comando mostrará uma chave que deve ser colocada no formulário de inscrição da sede
   - troque `<CIDADE>` pela cidade na qual deseja abrir uma sede, por exemplo:
```sh
quero-ser-sede Santo Antônio do Leverger
```