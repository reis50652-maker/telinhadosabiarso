# TELINHA — protótipo atualizado

Interface em React + Vite, com identidade preta e vermelha e layout adaptável para telas menores.

## Requisitos
- Node.js 20 ou superior
- npm

## Executar no Windows 10
1. Extraia o ZIP.
2. Abra a pasta `telinha` no Explorador de Arquivos.
3. Clique na barra de endereço, digite `cmd` e pressione Enter.
4. Execute `npm install`.
5. Execute `npm run dev`.
6. Abra no Chrome o endereço local mostrado pelo Vite (normalmente `http://localhost:5173`).

## O que funciona nesta versão
- Interface responsiva.
- Criar salas locais com nome e senha.
- Abrir salas salvas no navegador.
- Verificação local da senha ao entrar pelo código.
- Captura/prévia local da tela pelo navegador, quando suportado e autorizado.
- Controles para solicitar resolução de 480p, 720p ou 1080p e 30 ou 60 FPS na captura local.
- Exibição das dimensões e FPS informados pelo navegador, quando disponíveis.
- Chat local de demonstração.
- Geração de link de convite demonstrativo.

## Limitações importantes
Este protótipo ainda NÃO transmite para outras pessoas pela internet. Salas, senhas e chat ficam apenas no navegador/dispositivo atual. O link copiado não concede acesso remoto real. Os controles de qualidade aplicam restrições à faixa de captura local quando o navegador permite; eles não controlam a qualidade de uma transmissão remota, pois o servidor de mídia ainda não foi integrado. O aparelho, sistema operacional, navegador e conteúdo capturado podem limitar a resolução e a taxa de quadros reais.

O site se adapta a telas de celular, mas isso NÃO é ainda um aplicativo Android ou iPhone instalável. Os aplicativos nativos serão desenvolvidos em uma etapa posterior, preferencialmente com Flutter e integração de captura de tela nativa.

## Próximas etapas para uma versão multiusuário real
1. Criar backend de autenticação e banco de dados.
2. Integrar LiveKit (ou SFU WebRTC equivalente) para publicar/receber tela, câmera e microfone entre dispositivos.
3. Criar tokens temporários de sala no servidor; nunca colocar chaves secretas no aplicativo.
4. Implementar convites com expiração, senhas com hash, papéis de anfitrião/convidado e remoção de participantes.
5. Implementar chat em tempo real.
6. Implementar gravação no servidor somente após consentimento explícito e indicador visível para todos.
7. Criar aplicativos Android/iOS (Flutter) com captura nativa e página web compatível com navegadores de computador/TV.

Não use este protótipo para compartilhar conteúdo sensível nem como serviço de segurança/privacidade.
