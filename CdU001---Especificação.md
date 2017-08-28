### CdU001 - Gerenciar Áudios

**Resumo:** Esse caso de uso define um conjunto de ações que o artista pode fazer para manter seus áudios (músicas ou podcasts) no sistema, aqui estão definidas ações como cadastrar o áudio com suas informações, coloca-lo em determinado álbum ou série, dar sua categoria e excluí-lo. É uma espécie de caso de uso CRUD. 

**Tipo: Concreto**

**Atores:Primário: Artista**


**Fluxo Principal de Eventos:**

P1. O artista insere um áudio no sistema.(T005)

P2. O artista informa se o áudio trata-se de uma música ou de um podcast. (RNG001,MSG001,(T005))

P3. O sistema exibe uma lista de categorias (diferentes para músicas ou podcasts) e permite que o artista selecione as que seu áudio se encaixe. (MSG002)

P4. O artista seleciona a(s) categoria(s) desejadas. (E1, RNG002)

P5. O sistema permite que o artista preencha alguns campos com informações sobre aquele áudio, como ano de lançamento, compositores, instrumentos utilizados, outros artistas que participaram, etc. (RNG003, MSG003,T005)

P6. O artista preenche essas informações.

P7. O sistema oferece ao artista uma lista de álbuns (para músicas) ou séries (para podcasts) daquele mesmo artista para que o áudio seja inserido. (RNG004, MSG004,T005)

P8. O artista escolhe um álbum ou série ou decide que o áudio não possui álbum ou série.

P9. O sistema pede que o usuário faça um upload de uma versão digital da Declaração de Direitos Autorais e de Uso do áudio, caso seja uma música. (RNG005, A1, MSG005,T005).

P10. O artista submete o documento.

P11. O sistema analisa o documento e valida o áudio para reprodução. (MSG006)

P12. O áudio é disponibilizado no sistema para ser ouvido por qualquer usuário.


**Fluxos Alternativos:**

**A1 Direitos de Podcasts.**

Pré-condição: Em P9 o áudio trata-se de um podcast, portanto não precisa de uma declaração de direitos autorais.

A1.1. Executa-se o P12 direto.


**A2. Editar Informações.**

A2.1. Após P11 o artista deseja editar alguma informação do áudio, então o sistema exibe um campo de edição para o áudio.

A2.2. O artista edita as informações desejadas (A3).

A2.3. O áudio disponibilizado com suas novas informações para ser ouvido por qualquer usuário.


**A3. Editar Compositor.**

A3.1. Em A2.2 o artista edita informações do áudio no campo do(s) compositor(es).

A3.2. Caso se trate de uma música, osistema irá solicitar um novo documento de Direitos Autorais e de Uso. (MSG007)

A4.3. O artista submete o documento.

A4.4. O sistema analisa o documento e valida o áudio para reprodução. (MSG006)

A4.5. O áudio disponibilizado com suas novas informações para ser ouvido por qualquer usuário.


**Fluxos de Exceção:**

**E1. Categorias demais.**

E1.1. Em P4 o artista seleciona mais de cinco categorias para seu áudio.

E1.2. O sistema exibe uma mensagem de erro.(MSG008)

E1.3. O P3 é executado novamente.


**E2. Documento com problemas.**

E2.1. Em P11 o sistema analisa o documento submetido em P10 e encontra erros.

E2.2. O sistema envia uma mensagem de erro para o artista e informa quais erros encontrou no documento. (MSG09)

E2.3. P9 é executado novamente.
