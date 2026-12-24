<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imagens/logo_fundo_escuro.png">
    <img src="imagens/logo.png" alt="Croquílio - croqui de acidente de trânsito" width="520">
  </picture>
</p>

Programa para Windows que monta o croqui de um acidente de trânsito sobre uma foto. É **de uso livre e código fechado** e funciona no seu computador, sem internet: as fotos do caso não saem dele.

### [Baixar o instalador](../../releases/latest)

![Tela do Croquílio com uma cena de exemplo](imagens/tela.png)

*A cena da imagem é inventada, só para mostrar o programa. Não é um caso real. Desenho da placa R-19 (adaptado): Amateria1121, Wikimedia Commons, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0).*

## O que faz

- Abre foto aérea, de drone ou do nível do solo, sem alterar o arquivo original.
- 71 veículos, incluindo caminhões, ônibus, cavalos, carrocerias soltas, reboques e carretinhas, com avarias por região (cabine e carroceria nos caminhões), tombados e capotados.
- Marcas no piso que se curvam e se moldam ponto a ponto: frenagem, derrapagem, arrastamento, manchas, poças e outras.
- Fragmentos avulsos ou em concentração, objetos do local e peças de veículos inteiras ou quebradas, com cor à escolha.
- Pedestre, corpo caído, poste e árvore.
- 269 itens de sinalização: placas, obras, sinalização de solo, semáforos e dispositivos.
- Guarda o caso em um arquivo `.croqui`, com a foto e o código de conferência dela (SHA-256).
- Exporta o croqui em PNG.

## O que a versão 1.0 não faz

- **Não tem escala nem medidas.** O croqui sai marcado "SEM ESCALA".
- Ainda não tem norte, numeração, legenda, quadro de identificação nem PDF.
- Não gera laudo, não calcula velocidade ou dinâmica e não atribui culpa.
- O desenho **não distingue o constatado, o informado e o inferido**: indique isso no seu laudo.
- Os códigos, nomes e desenhos de placas e da sinalização de solo vêm de fontes secundárias ou foram desenhados pelo programa: **confira no manual do CONTRAN**.
- Marcas, manchas e fragmentos são desenho do autor do croqui: estrias, gotas e cacos não representam número, posição nem medida.
- As dimensões dos veículos são aproximadas e as avarias são um desenho ilustrativo.

## Instalar

Windows 10 ou 11, 64 bits (testado no Windows 10).

1. Baixe `Croquilio-1.0-instalador.exe` na [página da versão](../../releases/latest).
2. O instalador não tem assinatura digital, por isso o Windows pode mostrar o aviso "O Windows protegeu o computador". Antes de continuar, confira se o arquivo é o mesmo publicado. No PowerShell, na pasta do download:
   ```powershell
   Get-FileHash .\Croquilio-1.0-instalador.exe
   ```
   O resultado deve ser igual ao SHA-256 informado na página da versão. Se for, clique em "Mais informações" e em "Executar assim mesmo".
3. Leia e aceite a licença. Não é preciso senha de administrador.

## Licença

Uso livre (gratuito) e código fechado. O software é fornecido sem garantias, e o uso é por conta e risco de quem usa. Leia o [contrato de licença](LICENCA.txt) e os [componentes de terceiros](TERCEIROS.txt).

Este repositório é a página do programa: ele não contém o código-fonte do Croquílio.

O Croquílio usa o Qt e o Qt for Python (PySide6), sob a licença [GNU LGPL v3](https://www.gnu.org/licenses/lgpl-3.0.html). O código-fonte dessas bibliotecas está em [Qt 6.12.1](https://download.qt.io/official_releases/qt/6.12/6.12.1/) e [PySide6 6.12.1](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.1-src/).

## Autor

**Thierry de Oliveira Ciaramicolo**
Perito Criminal

© 2026
