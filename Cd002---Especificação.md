# CdU002 – Ouvir música

**Resumo:** Este caso de uso diz respeito à ação de ouvir músicas no sistema de streaming. Assume-se que a forma mais comum de se ouvir músicas é pesquisando-as no sistema, podendo também ser ouvidas por álbum.

**Tipo:** Concreto

**Atores:** Primário: Usuário




## **Fluxo Principal de Eventos:**

P1. O Sistema exibe a tela inicial([A1](https://github.com/enricobarragon/trabalhoaps/wiki/Cd002---Especifica%C3%A7%C3%A3o#a1-ouvir-m%C3%BAsicas-por-%C3%A1lbum), [A3](https://github.com/enricobarragon/trabalhoaps/wiki/Cd002---Especifica%C3%A7%C3%A3o#a3-buscar-m%C3%BAsicas-por-categoria), t001)

P2. O Usuário solicita pesquisar uma música

P3. O sistema apresenta a interface de pesquisa de músicas.

P4. O Usuário pesquisa o título de uma música. ([E1](https://github.com/enricobarragon/trabalhoaps/wiki/Cd002---Especifica%C3%A7%C3%A3o#e1-nenhum-t%C3%ADtulo-encontrado))

P5. O Sistema busca as músicas que possuem os caracteres pesquisados no título.

P6. O Sistema apresenta ao Usuário os títulos encontrados (T002)

P7. O Usuário seleciona o título desejado

P8. O Sistema executa o áudio desejado


## **Fluxos Alternativos:**
### A1. Ouvir músicas por álbum

A1.1. Após P1, o Usuário seleciona a opção Ver Álbuns

A1.2. O Sistema apresenta os álbuns que estão cadastrados no sistema. ([A2](https://github.com/enricobarragon/trabalhoaps/wiki/Cd002---Especifica%C3%A7%C3%A3o#a2-ouvir-o-%C3%A1lbum-inteiro), T003)

A1.3. O Usuário seleciona um álbum

A1.2. O Sistema exibe a listagem de músicas do álbum (T004)

A1.3. Retorna ao fluxo principal em P7


### **A2. Ouvir o álbum inteiro**

A2.1. Após A1.2 o Usuário seleciona a opção ouvir álbum

A2.2. O sistema, então, executa em sequência todas as músicas que estão cadastradas no álbum.


### **A3. Buscar músicas por categoria**

A3.1 Após P1, o Usuário seleciona a opção buscar por categoria

A3.2 O sistema apresenta todas as categorias ([RNG007](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng007))

A3.3 O Usuário seleciona as categorias que quer usar como filtro

A3.4 O Sistema busca as músicas que se encaixam nas categorias selecionadas. ([E1](https://github.com/enricobarragon/trabalhoaps/wiki/Cd002---Especifica%C3%A7%C3%A3o#e1-nenhum-t%C3%ADtulo-encontrado))

A3.5 O sistema apresenta as músicas que se encaixam nas categorias selecionadas

A3.6 Retorna ao fluxo principal em P7

## **Fluxos de Exceção:**

### **E1. Nenhum título encontrado**

E1.1. Em P5 ou A3.4 o sistema não encontra nenhuma música nos moldes da pesquisa.

E1.2. O sistema avisa que não foi encontrado nenhuma música nos moldes da pesquisa [[MSG009](https://github.com/enricobarragon/trabalhoaps/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg009)]

E1.3. Retorna ao fluxo principal em P2
