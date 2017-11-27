# CdU003 – Gerenciar Playlist
**Resumo:** Esse caso de uso define um conjunto de ações que o usuário pode fazer para organizar/criar suas playlists no sistema, tendo ações como: Adicionar uma música a uma determinada playlist, escolher a ordem de reprodução, remover uma música. É uma espécie de caso de uso CRUD.

**Tipo:** Concreto

**Atores:** Primário: Usuário


## **Fluxo Principal de Eventos:**
P1. O usuário solicita gerenciar uma playlist. 

P2. O sistema apresenta as opções de criação ou edição da playlist. 
([RNG013](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng013), [T8](https://github.com/enricobarragon/trabalhoaps/wiki/Prot%C3%B3tipos#t008))

P3. O usuário solicita criar uma nova playlist. ([A1](https://github.com/enricobarragon/trabalhoaps/wiki/CdU003---Especifica%C3%A7%C3%A3o-(gerenciar-playlist)#a1-editar-playlist))

P4. O sistema oferece campos para nome e descrição da playlist e opções para privacidade da playlist. ([RNG008](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng008), [RNG010](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng010), [RNG011](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng011), [T9](https://github.com/enricobarragon/trabalhoaps/wiki/Prot%C3%B3tipos#t009))
			                             
P5. O usuário insere o nome e a descrição da playlist e a configura como privada.
							                                        
P6. O sistema apresenta a lista de músicas favoritas daquele usuário para que ele selecione as desejadas para a playlist. ([RNG012](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng012), [MSG010](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg010), [T9](https://github.com/enricobarragon/trabalhoaps/wiki/Prot%C3%B3tipos#t009))			                                                 

P7. O usuário seleciona as músicas desejadas e solicita inseri-las na playlist. ([E1](https://github.com/enricobarragon/trabalhoaps/wiki/CdU003---Especifica%C3%A7%C3%A3o-(gerenciar-playlist)#e1-m%C3%BAsica-repetida))	                            

P8. O sistema oferece a opção de navegar pelo sistema em busca de outras músicas para a playlist. ([RNG014](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng014), [MSG011](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg011), [T9](https://github.com/enricobarragon/trabalhoaps/wiki/Prot%C3%B3tipos#t009))	                                                                        

P9. O usuário navega pelo sistema e seleciona músicas para sua playlist. ([E1](https://github.com/enricobarragon/trabalhoaps/wiki/CdU003---Especifica%C3%A7%C3%A3o-(gerenciar-playlist)#e1-m%C3%BAsica-repetida), [T10](https://github.com/enricobarragon/trabalhoaps/wiki/Prot%C3%B3tipos#t010))                                                                                                     

P10. O sistema libera a playlist na lista de playlists daquele usuário.                      

P11. O caso de uso encerra.

## Fluxos Alternativos:
### A1 Editar playlist
A1.1. Em P3 o usuário solicita editar a playlist.
                                                           
A1.2. O sistema oferece a lista com as playlists daquele usuário.
		                 
A1.3. O usuário seleciona a playlist que quer editar. ([RNG015](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng015))
			                    
A1.4. O sistema apresenta uma lista de atributos que podem ser editados. ([RNG009](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng009), [T12](https://github.com/enricobarragon/trabalhoaps/wiki/Prot%C3%B3tipos#t012))                                                                                                                   

A1.5. O usuário altera o que deseja.                                     		                 

A1.6. O caso de uso encerra. 

### A2. Privacidade pública.
A2.1. Em P11 o usuário configura a privacidade de sua playlist como pública.

A2.2. O sistema libera a playlist na lista de playlists daquele usuário, na lista de playlists públicas e fornece um link de compartilhamento.

A2.3. O caso de uso encerra.


## Fluxos de Exceção:

### E1. Música repetida.

E1.1. Em P7 ou P9 o usuário solicita inserir uma música que já está naquela playlist.

E1.2. O sistema exibe uma mensagem informando que aquela música já está na playlist. Na janela da mensagem a um botão ‘OK’. ([RNG016](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng016), [MSG012](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg012), [T11](https://github.com/enricobarragon/trabalhoaps/wiki/Prot%C3%B3tipos#t011))

E1.3. O usuário clica em ‘OK’.								           

E1.4. O caso de uso retorna ao passo em que estava e segue normalmente.
