# CdU001 - Gerenciar Áudios

**Resumo:** Esse caso de uso define um conjunto de ações que o artista pode fazer para manter seus áudios (músicas ou podcasts) no sistema, aqui estão definidas ações como cadastrar o áudio com suas informações, coloca-lo em determinado álbum ou série, dar sua categoria e excluí-lo. É uma espécie de caso de uso CRUD.
 
**Tipo:** Concreto

**Atores:** Primário: Artista

## **Fluxo Principal de Eventos:**
P1. O sistema oferece uma tela para inserção de áudio.

P2. O artista insere um áudio no sistema.

P3. O sistema também oferece uma opção de escolha para o áudio ser música ou podcast. (RNG001, MSG001)

P4. O artista informa se o áudio trata-se de uma música. (A1) 

P5. O sistema oferece para escolha uma lista de categorias (diferentes para músicas ou podcasts) e permite que o artista selecione as que sua música se encaixe. (RNG002, MSG002) 

P6. O artista seleciona a(s) categoria(s) desejadas. (E1)

P7. O sistema permite que o artista preencha alguns campos com informações sobre aquela música, como ano de lançamento, compositores, instrumentos utilizados, outros artistas que participaram, etc. (RNG003, MSG003) 

P8. O artista preenche essas informações.

P9. O sistema oferece ao artista uma lista de álbuns daquele mesmo artista para que a música seja inserida. (RNG004, MSG004) 

P10. O artista escolhe um álbum ou decide que a música não está em nenhum álbum.

P11. O sistema pede que o artista faça um upload de uma versão digital da Declaração de Direitos Autorais e de Uso do áudio. (RNG005, MSG005).

P12. O artista submete o documento.

P13. O sistema analisa o documento e valida o áudio para reprodução. (MSG006,E2)

P14. O áudio é disponibilizado no sistema para ser ouvido por qualquer usuário.

P15. O caso de uso encerra.

## Fluxos Alternativos:
### A1 Podcasts.
Pré-condição: Em P9 o áudio trata-se de um podcast, portanto não precisa de uma declaração de direitos autorais.

A1.1. Em P4, o artista seleciona que o áudio é um Podcast.

A1.2. O sistema oferece para escolha uma lista de categorias (diferentes para músicas ou podcasts) e permite que o artista selecione as que seu podcast se encaixe. (RNG002, MSG002)

A1.3. O artista seleciona a(s) categoria(s) desejadas. (E1)

A1.4. O sistema permite que o artista preencha alguns campos com informações sobre aquele podcast, como ano de lançamento, outros artistas que participaram, etc. (RNG003, MSG003)

A1.5. O artista preenche essas informações.

A1.6. O sistema oferece ao artista uma lista de séries daquele mesmo artista para que o podcast seja inserido. (RNG004, MSG004)

A1.7. O artista escolhe um álbum ou decide que o podcast não está em nenhuma série.

A1.8. O áudio é disponibilizado no sistema para ser ouvido por qualquer usuário.

A1.9. O caso de uso encerra.

## Fluxos de Exceção:
### E1. Categorias demais.
E1.1. Em P6 o artista seleciona mais de cinco categorias para seu áudio.

E1.2. O sistema exibe uma mensagem de erro. (MSG007)

E1.3. P5 é executado novamente.

### E2. Documento com problemas.

E2.1. Em P13 o sistema analisa o documento submetido em P12 e encontra erros.

E2.2. O sistema envia uma mensagem de erro para o artista e informa quais erros encontrou no documento. (MSG008)

E2.3. P9 é executado novamente.



