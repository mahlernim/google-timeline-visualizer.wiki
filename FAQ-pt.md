# Perguntas frequentes

[[English|FAQ]] · [[한국어|FAQ-ko]] · [[日本語|FAQ-ja]] · [[Español|FAQ-es]] · **Português** · [[简体中文|FAQ-zh-CN]] · [[Français|FAQ-fr]]

## Quais dados o Timeline Visualizer usa?

Ele cria uma animação de viagem a partir de um arquivo `Timeline.json` exportado do Google Maps. Não usa o Google Fotos, metadados de fotos nem a localização atual do aparelho.

## Funciona no iPhone ou iPad?

Sim. Use o [aplicativo web](https://ahn-lab.org/google-timeline-visualizer/) em um navegador moderno. No iPhone ou iPad, exporte os dados em **Google Maps → foto do perfil → Configurações → Conteúdo pessoal → Exportar dados da Linha do tempo**.

O APK é somente para Android. Não tente instalá-lo em um aparelho Apple.

## O que devo baixar no Android?

Abra a [versão mais recente](https://github.com/mahlernim/google-timeline-visualizer/releases/latest) e baixe o único arquivo cujo nome termina em `.apk`. Os arquivos de código-fonte e de checksum não são necessários para instalar o aplicativo.

Baixe o APK somente deste repositório.

## Por que não encontro o aplicativo no Google Play?

O aplicativo ainda não aparece na pesquisa pública do Google Play. Instale o APK da versão mais recente no GitHub. O Android pode pedir permissão temporária para o navegador ou gerenciador de arquivos instalar aplicativos desconhecidos. Você pode desativar essa permissão após a instalação.

É necessário Android 8.0 ou mais recente.

## Como exporto o Timeline.json?

No Android, abra **Configurações do aparelho → Localização → Serviços de localização → Linha do tempo → Exportar dados da Linha do tempo**. Os nomes podem variar conforme o aparelho.

No iPhone ou iPad, abra **Google Maps → foto do perfil → Configurações → Conteúdo pessoal → Exportar dados da Linha do tempo**.

Se o menu não aparecer, consulte a [ajuda da Linha do tempo do Google Maps](https://support.google.com/maps/answer/6258979?hl=pt-BR).

## Por que minha Linha do tempo está vazia ou faltam viagens antigas?

O Timeline Visualizer só pode mostrar dados que já estão no arquivo exportado. Ele não consegue reconstruir localizações de um período em que a Linha do tempo do Google Maps estava desativada.

Se o histórico desapareceu após trocar ou redefinir o aparelho, consulte primeiro o [guia de restauração](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.md). Restaure o histórico no Google Maps e depois exporte um novo arquivo JSON.

## Há suporte para Apple Maps ou outros arquivos de localização?

Ainda não. A entrada compatível é a exportação JSON da Linha do tempo do Google Maps. O Apple Maps usa outro formato. Acompanhe ou comente na [solicitação do Apple Maps](https://github.com/mahlernim/google-timeline-visualizer/issues/100) em vez de abrir uma Issue duplicada.

## Meu histórico de localização é enviado para algum servidor?

O aplicativo Android processa o JSON e cria os arquivos no próprio aparelho. O aplicativo web faz o processamento na aba do navegador. O JSON, a rota completa, os títulos, os quadros e os vídeos gerados não são enviados ao desenvolvedor.

Os mapas vêm da CARTO e usam dados do OpenStreetMap. As solicitações de blocos do mapa e as informações normais de rede podem revelar à CARTO as áreas exibidas. O aplicativo web também usa o Cloudflare Web Analytics de forma agregada, sem incluir o conteúdo da Linha do tempo ou as coordenadas da rota.

Leia a [explicação de privacidade do Android](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.md) ou a [explicação de privacidade da web](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md).

## Posso ocultar minha casa, meu trabalho ou outro local privado?

Um recurso de locais privados está em teste, mas ainda não faz parte da versão estável normal. Revise cuidadosamente todo vídeo ou imagem antes de compartilhar publicamente.

## O que faço se a importação ou a criação do vídeo falhar?

1. Atualize para a [versão mais recente](https://github.com/mahlernim/google-timeline-visualizer/releases/latest).
2. Confirme que o arquivo é a exportação JSON da Linha do tempo do Google Maps, e não um ZIP ou outro JSON.
3. Tente um intervalo de datas menor, especialmente em aparelhos com pouca memória.
4. Anote a versão do aplicativo, a versão do Android ou navegador, o modelo do aparelho, o tamanho aproximado do JSON, o período selecionado e a mensagem de erro exata.
5. Pergunte primeiro em [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a). Abra uma Issue se o problema puder ser reproduzido.

Nunca anexe nem publique o Timeline JSON completo. Ele contém um histórico de localização sensível. Se for necessário um exemplo, crie uma pequena amostra anonimizada que preserve apenas a estrutura necessária.

## Onde faço uma pergunta ou sugiro um recurso?

- Use [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a) para ajuda e dúvidas de uso.
- Use [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas) para sugestões iniciais.
- Use [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues) para erros reproduzíveis ou recursos concretos e verificáveis.

Pesquise primeiro na Wiki, nas Discussions e nas Issues abertas e fechadas.
