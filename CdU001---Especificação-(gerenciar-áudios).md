# CdU001 - Gerenciar Áudios

**Resumo:** Esse caso de uso define um conjunto de ações que o artista pode fazer para manter seus áudios (músicas ou podcasts) no sistema, aqui estão definidas ações como cadastrar o áudio com suas informações, coloca-lo em determinado álbum ou série, dar sua categoria e excluí-lo. É uma espécie de caso de uso CRUD.
 
**Tipo:** Concreto

**Atores:** Primário: Artista
            Secundário: Sistema de validação de Direitos Autorais

## **Fluxo Principal de Eventos:**
P1. O artista solicita gerenciar áudios.

P2. O sistema apresenta as opções de listar e adicionar áudios. 

P3. O artista solicita inserir um áudio.

P4. O sistema apresenta formulário para adicionar informações e áudio. 

P5. O artista informa os dados solicitados para música.(A1)

P6. O artista solicita vincular a música a um álbum.

P7. O sistema apresenta formulário para busca de álbuns.

P8. O artista informa um critério.

P9. O sistema apresenta os álbuns do artista que atendem ao critério.

P10. O artista solicita vincular o áudio salvo ao álbum selecionado. (A2)

P11. O sistema analisa o documento e valida o áudio para reprodução. [E1] 

P12. O sistema atualiza o álbum com o novo áudio e o disponibiliza ao público.

P13. O sistema notifica os envolvidos executando o caso de uso Notificar Envolvidos.

P14. O caso de uso encerra.



## Fluxos Alternativos:
### A1 Podcasts.

A1.1. Em P5, o artista insere os dados e diz que o áudio se trata de um podcast.

[...]


### A2 Álbum novo.

A1.1. Em P10, o artista solicita criar um álbum novo.

[...]

## Fluxos de Exceção:

### E1. Documento e/ou arquivo com problemas.

E2.1. Em P11 o sistema analisa o documento e o arquivo de áudio e encontra erros.

[...]




