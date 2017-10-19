# CdU003 – Gerenciar Playlist
**Resumo:** Esse caso de uso define um conjunto de ações que o usuário pode fazer para organizar/criar suas playlists no sistema, tendo ações como: Adicionar uma música a uma determinada playlist, escolher a ordem de reprodução, remover uma música. É uma espécie de caso de uso CRUD.

**Tipo:** Concreto

**Atores:** Primário: Usuário


## **Fluxo Principal de Eventos:**
P1. O usuário solicita gerenciar uma playlist.

P2. O sistema apresenta as opções de criação ou edição da playlist.

P3. O usuário solicita criar uma nova playlist. (A1)

P4. O sistema oferece campos para nome e descrição da playlist e opções para privacidade da playlist. (RNG008, RNG010)
			                             
P5. O usuário insere o nome e a descrição da playlist e a configura como privada.
							                                        
P6. O sistema apresenta a lista de músicas favoritas daquele usuário para que ele selecione as desejadas para a playlist. (MSG010)			                                                 

P7. O usuário seleciona as músicas desejadas e solicita inseri-las na playlist. (E1)	                            

P8. O sistema oferece a opção de navegar pelo sistema em busca de outras músicas para a playlist. (MSG011)	                                                                        

P9. O usuário navega pelo sistema e seleciona músicas para sua playlist. (E1)                                                                                                     

P10. O sistema libera a playlist na lista de playlists daquele usuário.                      

P11. O caso de uso encerra.

## Fluxos Alternativos:
### A1 Editar playlist
A1.1. Em P3 o usuário solicita editar a playlist.
                                                           
A1.2. O sistema oferece a lista com as playlists daquele usuário.
		                 
A1.3. O usuário seleciona a playlist que quer editar.
			                    
A1.4. O sistema apresenta uma lista de atributos que podem ser editados. (RNG009)                                                                                                                   

A1.5. O usuário altera o que deseja.                                     		                 

A1.6. O caso de uso encerra. 

### A2. Privacidade pública.
A2.1. Em P11 o usuário configura a privacidade de sua playlist como pública.

A2.2. O sistema libera a playlist na lista de playlists daquele usuário, na lista de playlists públicas e fornece um link de compartilhamento.

A2.3. O caso de uso encerra.


## Fluxos de Exceção:

### E1. Música repetida.

E1.1. Em P7 ou P9 o usuário solicita inserir uma música que já está naquela playlist.

E1.2. O sistema exibe uma mensagem informando que aquela música já está na playlist. Na janela da mensagem a um botão ‘OK’. (MSG012)

E1.3. O usuário clica em ‘OK’.								           

E1.4. O caso de uso retorna ao passo em que estava e segue normalmente.
