# Servidor_em_C
Desenvolvendo uma aplicação com Fork.

A estrutura do código é explicada a seguir:


Biblioteca: inclusão de bibliotecas necessárias para manipulação de soquetes e comunicação em rede.
 

Função error: exibe mensagens de erro e encerra o programa.
 

A função main no servidor:
Verifica se o número da porta foi fornecido como argumento.
Cria um soquete para comunicação.
Associa o soquete a um endereço IP e porta específicos.
Coloca o soquete em modo de escuta para aceitar conexões.
Entra em um loop infinito para aceitar e processar conexões.
Cria um novo processo para tratá-la para cada conexão aceita.
 

Processo-filho:
Fecha o soquete original (sockfd).
Lê dados do cliente através do novo socket (newsockfd).
Exibe a mensagem recebida.
Envia uma resposta para o cliente.
Fecha o novo soquete e encerra o processo-filho.
 

Processo-pai:
Fecha o novo socket (newsockfd) e retorna ao início do loop para aceitar a próxima conexão.
