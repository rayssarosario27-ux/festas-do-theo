# Álbum Digital de Família | Versão inicial

**Problema e público.** Fotos e vídeos espalhados em conversas e pastas são difíceis de encontrar depois. O projeto organiza lembranças em um catálogo para familiares e convidados autorizados. Quem administra o álbum tem uma área separada para organizar o conteúdo e cuidar dos pedidos de acesso.

**Como funciona.** O visitante passa por cadastro, verificação por e-mail e aprovação antes de navegar pelos álbuns. O catálogo separa aniversários de outros momentos da família. No painel, a pessoa responsável pode criar álbuns, ajustar capas e legendas e enviar arquivos. Por exemplo, ao organizar um aniversário, ela pode criar um álbum para aquela data, escolher a capa e adicionar as fotos e os vídeos sem alterar as páginas do site.

**Como as partes se conectam.** As telas HTML chamam uma API em Google Apps Script para carregar o catálogo e executar as tarefas de conta e administração. O Apps Script organiza e lista a mídia em pastas do Google Drive. Planilhas Google guardam registros de apoio, como os de usuários, sessões e legendas.

**Tecnologias.** HTML, CSS e JavaScript compõem a interface. Google Apps Script liga as telas ao Drive e às planilhas. O manifesto permite instalar o site como aplicativo da web (PWA). Um service worker guarda arquivos da interface para ajudar na navegação offline; os vídeos e fotos do Drive e as chamadas à API continuam dependendo de conexão.

**Escopo.** Esta documentação descreve a versão inicial contida neste repositório, não a reescrita posterior.
