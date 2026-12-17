<p align="center"><img src="assets/logo.png" width="112" alt="Dib Asset Studio"></p>

<h1 align="center">Dib Asset Studio</h1>
<p align="center"><b>Oficina de conteúdo FiveM</b> by Dibeira Studios</p>

Programa para Windows que analisa, otimiza e cria assets de GTA V / FiveM: pinturas de veículos, roupas e mapas.

Seus arquivos nunca saem do computador: não há conta, servidor nem upload. A única conexão do app é para procurar atualizações aqui.

## Download

**[Baixar a versão mais recente](https://github.com/victordib/dib-asset-studio-releases/releases/latest)**: em *Assets*, baixe o arquivo `Dib-Asset-Studio-Setup-<versão>.exe`.

As notas de cada versão, com o que mudou, ficam na [lista de releases](https://github.com/victordib/dib-asset-studio-releases/releases).

## Instalação

1. Execute o `Dib-Asset-Studio-Setup-<versão>.exe` e siga o instalador. Ele segue o idioma do Windows (Português ou Inglês).
2. Se o Windows mostrar **"O Windows protegeu o computador"**, clique em **Mais informações** e depois em **Executar assim mesmo**. Esse aviso aparece porque o instalador ainda não tem assinatura digital.

### Requisitos
- Windows 10 ou 11 (64 bits).
- [7-Zip](https://www.7-zip.org/), só para importar arquivos compactados (ZIP, RAR e 7Z).

## Atualizações

O app procura versões novas sozinho. Quando encontra uma, baixa em segundo plano e mostra um aviso no canto inferior esquerdo: clique para reiniciar já na versão nova. Se você só fechar o app, a atualização é instalada nesse momento.

As versões anteriores à 0.2.19 não têm a atualização automática: quem estiver nelas precisa instalar a versão nova uma vez, manualmente.

## Capturas

**Painel**: visão geral da pasta aberta: tamanho, integridade, escrow e arquivos duplicados.
![Painel](assets/painel.png)

**Conflitos de Mapa**: onde um mapa atrapalha o outro, com o que fazer em cada caso.
![Conflitos de Mapa](assets/mapas-conflitos.png)

**Texturas dos mapas**: economia estimada por preset e os arquivos que mais ganham.
![Texturas dos mapas](assets/mapas-texturas.png)

**Otimizador de Roupas**: análise das texturas e modelos, com a economia antes de aplicar.
![Otimizador de Roupas](assets/roupas.png)

## O que o app faz

- **Explorador de Assets:** abre uma pasta de resources ou um arquivo compactado e mostra o que tem dentro: veículos, roupas, mapas, arquivos duplicados e arquivos com escrow.
- **Estúdio de Pintura:** cria e edita pinturas de veículos com camadas, textos e imagens, com pré-visualização em 3D, e exporta um resource pronto para o servidor.
- **Otimizador de Roupas:** diminui o tamanho das texturas das roupas sem estragar o visual, mostrando a economia antes de aplicar.
- **Conflitos de Mapa:** aponta onde um mapa atrapalha o outro e corrige o que você marcar: arquivos repetidos, props duplicados, objetos visíveis de longe demais e texturas pesadas.

Quando altera arquivos, o app gera por padrão uma cópia corrigida e não mexe nos originais. Se você escolher corrigir no lugar, ele faz backup antes, e o backup pode ser restaurado pelo próprio app. Arquivos com escrow nunca são alterados.

Sempre teste o resultado no FiveM antes de publicar no seu servidor.
