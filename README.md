# SimHub Dash Display

\>\> [ATUALIZAÇÕES](https://github.com/AleixoLucas42/simhub-dash-display/releases) \<\<


Painel auxiliar para acompanhar informações da sua sessão de corrida pelo SimHub. Este guia é para configuração e uso do aparelho; é necessário adquirir o mesmo.

![SimDash](ALXV28P.jpg)

## O que você precisa

- O painel SimHub Dash Display (Adquirir o dispositivo).
- Um cabo USB com transferência de dados (Incluso).
- Um computador Windows com o [SimHub](https://www.simhubdash.com/) instalado.
- Um jogo reconhecido pelo SimHub e com telemetria disponível.

O painel se conecta ao computador por USB somente.

## Primeira configuração

1. Conecte o painel ao computador usando o cabo USB.
2. No Windows, abra o **Gerenciador de Dispositivos** e localize a porta COM atribuída ao painel em **Portas (COM e LPT)**.
3. No SimHub, abra **Settings > Plugins** e habilite **[Custom Serial Devices](https://github.com/SHWotever/SimHub/wiki/Custom-serial-devices)**, caso ainda não esteja habilitado.
4. Abra **[Custom Serial Devices](https://github.com/SHWotever/SimHub/wiki/Custom-serial-devices)** no menu lateral e escolha **Import/Export settings** para importar o arquivo [`simhub_settings.shsds`](./simhub_settings.shsds).
5. Nas configurações importadas, selecione a porta COM do painel e deixe o dispositivo e a mensagem de atualização habilitados.
6. Abra um jogo compatível e confirme que o SimHub está recebendo os dados.

> **Importante:** o arquivo de configuração incluído está definido para `COM7`, que pode não ser a porta do seu computador. Selecione a porta COM que o Windows atribuiu ao painel.

Depois da configuração inicial, o SimHub envia os dados ao painel sempre que o dispositivo estiver conectado e habilitado.

## Usar o painel

Toque no lado esquerdo ou direito do display para **alternar entre as telas**. Na tela de shift, que aparece em outra orientação, toque na metade de cima ou de baixo.

As telas mostram:

- Dashboard de corrida ou de caminhão, selecionado automaticamente pelo jogo detectado. O layout ETS2 destaca velocidade, marcha, RPM, controle de cruzeiro, combustível, dano e indicadores do caminhão.
- Tempos de volta e delta.
- Desafio de consistência de velocidade.
- Pressão e temperatura dos pneus.
- Histórico do acelerador e do freio.
- Indicador de troca de marcha.
- QR code para abrir a página pública do projeto, acessível pelo botão `Setup` (engrenagem) na tela de configuração.
- Nome do jogo detectado pelo SimHub na parte inferior da tela de configuração.

Na tela de pneus, use `-` e `+` para ajustar o TARGET de pressão em passos de 0,1 PSI. O valor começa em 26,8 PSI e volta a esse padrão quando o aparelho reinicia. Ajustar o TARGET não altera a pressão do carro; ele define o valor ideal para comparação.

Cada pneu mostra a pressão atual, a temperatura e uma sugestão de ajuste em PSI: `+0.5 PSI` indica aumentar a configuração em 0,5 PSI, `-0.5 PSI` indica reduzir em 0,5 PSI e `OK` indica que está dentro de 0,2 PSI do TARGET. Quando o jogo envia pressão ou temperatura como zero, o painel mantém o último valor válido recebido. Alertas de bandeira, largada, box, TC/ABS, carros próximos e shift light não interrompem nem alteram a tela de pneus.

Bandeiras e alertas importantes podem ocupar temporariamente o display. Se o painel perder a comunicação com o SimHub, mostrará **WAITING FOR SIMHUB**. Nessa tela, o botão **START DEMO** inicia uma demonstração de 30 segundos e a engrenagem no canto superior direito abre o QR code do projeto, mesmo sem conexão.

Quando a bandeira quadriculada estiver ativa, o padrão preto e branco desliza horizontalmente.

As setas do carro aparecem como setas amarelas piscando no painel.

## Dúvidas e solução de problemas

### O painel mostra "WAITING FOR SIMHUB"

Confirme que o cabo USB suporta dados, que o painel está conectado à porta COM correta e que **[Custom Serial Devices](https://github.com/SHWotever/SimHub/wiki/Custom-serial-devices)** e o dispositivo importado estão habilitados no SimHub. Feche e reabra o SimHub após conferir as configurações.

### Não encontro a porta COM

Desconecte e conecte o cabo novamente e confira o Gerenciador de Dispositivos. Tente outro cabo USB com dados e outra porta USB do computador.

### O painel está conectado, mas os valores não mudam

Verifique se o jogo está aberto, se o SimHub reconhece a sessão e se o jogo fornece as informações esperadas. Os dados disponíveis podem variar entre jogos.

### O SimHub não consegue conectar ao painel

Outro programa pode estar usando a porta COM. Feche monitores seriais, ferramentas de teste e qualquer outro programa conectado ao painel e tente novamente.

### Como atualizo o firmware?

Utilize a sessão de [Releases](https://github.com/AleixoLucas42/simhub-dash-display/releases) para atualizar a versão do dispositivo. Se necessário, desbloqueie o atualizador nas propriedades do executavel no windows.

![unblock](unblock.png)

## Mais informações

Para ajuda com o plugin serial, consulte a [documentação do Custom Serial Devices no SimHub](https://github.com/SHWotever/SimHub/wiki/Custom-serial-devices).
