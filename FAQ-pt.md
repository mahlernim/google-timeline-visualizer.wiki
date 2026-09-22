# Perguntas frequentes

[[English|FAQ]] · [[한국어|FAQ-ko]] · [[日本語|FAQ-ja]] · [[Español|FAQ-es]] · **Português** · [[简体中文|FAQ-zh-CN]] · [[Français|FAQ-fr]]

- Android · [Instale o Timeline Visualizer Original da MahlerLab pelo Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)
- iPhone, iPad ou computador · [Abra o aplicativo web](https://ahn-lab.org/google-timeline-visualizer/)

## Quais dados o Timeline Visualizer usa?

Ele cria uma animação de viagem a partir de um arquivo JSON da Linha do tempo exportado do Google Maps, como `Timeline.json` ou `location-history.json`. Não usa o Google Fotos, metadados de fotos nem a localização atual do aparelho.

## Funciona no iPhone, iPad ou computador?

Sim. Use o [aplicativo web](https://ahn-lab.org/google-timeline-visualizer/) em um navegador compatível, sem instalar nada. No iPhone ou iPad, exporte os dados em **Google Maps → foto do perfil → Configurações → Conteúdo pessoal → Exportar dados da Linha do tempo** e salve o JSON em Arquivos. Para usar no computador, exporte o JSON no telefone, transfira o arquivo para o computador e abra-o no aplicativo web.

Para criar MP4 no iPhone ou iPad, é necessário Safari 16.4 ou mais recente com suporte à codificação H.264. Mantenha a aba do navegador aberta enquanto o vídeo é criado. O APK é somente para Android.

## Como instalo o aplicativo no Android?

Instale o [Timeline Visualizer Original da MahlerLab pelo Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer). É necessário Android 8.0 ou mais recente. O Google Play informa se seu aparelho e seu país são compatíveis.

Como alternativa, abra a [versão mais recente no GitHub](https://github.com/mahlernim/google-timeline-visualizer/releases/latest) e baixe o arquivo cujo nome termina em `.apk`. Os arquivos de código-fonte e de checksum não são necessários para instalar o aplicativo. Baixe o APK somente deste repositório.

Somente ao instalar o APK, o Android pode pedir permissão temporária para o navegador ou gerenciador de arquivos instalar aplicativos desconhecidos. Você pode desativar essa permissão após a instalação.

## Como reconheço o aplicativo original?

No Google Play, procure [Timeline Visualizer Original](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer) e confira se o desenvolvedor é **MahlerLab**. O site oficial é [ahn-lab.org/google-timeline-visualizer/](https://ahn-lab.org/google-timeline-visualizer/) e o repositório do código-fonte é [mahlernim/google-timeline-visualizer](https://github.com/mahlernim/google-timeline-visualizer).

Outros aplicativos ou sites podem usar nomes semelhantes. Confira o desenvolvedor e use estes links oficiais. O Timeline Visualizer é independente e não é afiliado nem endossado pelo Google.

## Como exporto o Timeline.json?

No Android, abra **Configurações do aparelho → Localização → Serviços de localização → Linha do tempo → Exportar dados da Linha do tempo**. Os nomes podem variar conforme o aparelho.

No iPhone ou iPad, abra **Google Maps → foto do perfil → Configurações → Conteúdo pessoal → Exportar dados da Linha do tempo**.

Se o menu não aparecer, consulte a [ajuda da Linha do tempo do Google Maps](https://support.google.com/maps/answer/6258979?hl=pt-BR).

## Por que minha Linha do tempo está vazia ou faltam viagens antigas?

O Timeline Visualizer só pode mostrar dados da Linha do tempo que você importou. O diário de viagens do Android pode manter o histórico útil de importações anteriores. Ele não consegue reconstruir localizações de um período em que a Linha do tempo do Google Maps estava desativada.

Se o histórico desapareceu após trocar ou redefinir o aparelho, consulte primeiro o [guia de restauração](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.md). Restaure o histórico no Google Maps e depois exporte um novo arquivo JSON.

## Há suporte para Apple Maps ou outros arquivos de localização?

Ainda não. A entrada compatível é a exportação JSON da Linha do tempo do Google Maps. O Apple Maps usa outro formato. Acompanhe ou comente na [solicitação do Apple Maps](https://github.com/mahlernim/google-timeline-visualizer/issues/100) em vez de abrir uma Issue duplicada.

## Meu histórico de localização é enviado para algum servidor?

O aplicativo Android processa o JSON e cria os arquivos no próprio aparelho. O aplicativo web faz o processamento na aba do navegador. O JSON, a rota completa, os títulos, os quadros e os vídeos gerados não são enviados ao desenvolvedor.

O diário de viagens do Android mantém os trajetos importados no armazenamento privado deste aparelho. Ele fica fora do backup do Android e da transferência entre aparelhos. Limpar o armazenamento do aplicativo ou desinstalá-lo remove o diário. Guarde os arquivos exportados originais se precisar importá-los novamente.

Os mapas vêm da CARTO e usam dados do OpenStreetMap. As solicitações de blocos do mapa e as informações normais de rede podem revelar à CARTO as áreas exibidas. O aplicativo web também usa o Cloudflare Web Analytics de forma agregada, sem incluir o conteúdo da Linha do tempo ou as coordenadas da rota.

Leia a [explicação de privacidade do Android](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.md) ou a [explicação de privacidade da web](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md).

## Posso ocultar minha casa, meu trabalho ou outro local privado?

A versão estável não oculta a localização da sua casa, do seu trabalho ou de outros locais privados. No Android e no aplicativo web, a opção **Ocultar datas** remove a data sobreposta no vídeo e mantém a distância visível. Ela não altera o título nem oculta a rota. Revise o título e a rota completa de cada vídeo ou imagem antes de compartilhar publicamente.

## O que faço se a importação ou a criação do vídeo falhar?

1. Atualize o aplicativo Android pelo [Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer) ou pela [versão oficial no GitHub](https://github.com/mahlernim/google-timeline-visualizer/releases/latest), conforme a forma de instalação. Se estiver usando o aplicativo web, recarregue a página antes de selecionar o arquivo novamente.
2. Confirme que o arquivo é uma exportação JSON compatível da Linha do tempo do Google Maps, como `Timeline.json` ou `location-history.json`, e não um ZIP ou um JSON de outra origem.
3. Se a importação funcionar, mas a criação do vídeo falhar, tente um intervalo de datas menor, especialmente em aparelhos com pouca memória.
4. Anote a versão do aplicativo, a versão do Android ou navegador, o modelo do aparelho, o tamanho aproximado do JSON, o período selecionado e a mensagem de erro exata.
5. Pergunte primeiro em [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a). Abra uma Issue se o problema puder ser reproduzido.

Nunca anexe nem publique o Timeline JSON completo. Ele contém um histórico de localização sensível. Se for necessário um exemplo, crie uma pequena amostra anonimizada que preserve apenas a estrutura necessária.

## Onde faço uma pergunta ou sugiro um recurso?

- Use [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a) para ajuda e dúvidas de uso.
- Use [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas) para sugestões iniciais.
- Use [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues) para erros reproduzíveis ou recursos concretos e verificáveis.

Pesquise primeiro na Wiki, nas Discussions e nas Issues abertas e fechadas.
