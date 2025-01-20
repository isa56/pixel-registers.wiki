# Histórico de Alterações

| **Data** | **Versão** | **Descrição** |       **Autor**     |
|:--------:|:----------:|:-------------:|:-------------------:|
|2025.01.20|     0.0    | Criação do documento de requisitos básico |  [isa56](https://github.com/isa56) & [yoruwitch](https://github.com/yoruwitch)  |
|          |            |               |                     |
|          |            |               |                     |

# 1. Introdução
## 1.1. Objetivo

Este documento especifica os requisitos do “Pixel Registers”, fornecendo aos projetistas e desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização dos testes e homologação do sistema.

## 1.2. Escopo
* Sistema de gerenciamento de coleção de jogos.
* Armazenar dados de plataformas e jogos que o usuário possui, assim como informações de compras.
* Sistema Web cujo principal objetivo é armazenar dados da coleção de jogos do usuário.

## 1.3. Definições, acrônimos e abreviações

### 1.3.1. Identificação dos requisitos
Por convenção, a referência a requisitos é feita através do nome da subseção
onde eles estão descritos seguidos do identificador do requisito, de acordo com a
especificação a seguir: _[nome da subseção. identificador do requisito]_. Por exemplo, o requisito funcional de criação de um novo usuário seria: _[Incluir Usuário.RF01]_. Já de um requisito não-funcional, como funcionar em navegadores web modernos, seria: _[Uso em navegadores modernos.RNF01]_.

Os requisitos devem ser identificados com um identificador único. A numeração inicia com o identificador _[RF01]_ ou _[RNF01]_ e prossegue sendo incrementada à medida que forem surgindo novos requisitos.

### 1.3.2. Propriedades dos requisitos
Para estabelecer a prioridade dos requisitos, usamos as denominações "essencial", "importante" e "desejável".

- **Essencial** é o requisito sem o qual o sistema não entra em funcionamento.
- **Importante** é o requisito sem o qual o sistema entra em funcionamento, mas de forma não satisfatória.
- **Desejável** é o requisito sem o qual o sistema pode funcionar de forma satisfatória sem ele.

### 1.3.3. Atores
Pessoa que utilizará o sistema. Só temos um:
- **Usuário**: pessoa logada no sistema, que pode controlar sua coleção de jogos.

## 1.4. Referências
Esta sub-seção deve:
* Conter uma lista completa de todos os documentos referenciados na especificação
* Identificar cada documento adequadamente com título, autores, data, editor etc.
* Especificar as fontes de onde as referências foram obtidas


# 2. Descrição Geral
## 2.1. Requisitos funcionais

### 2.1.1. [RF01] Incluir usuário
**Prioridade:** [ ] Essencial.  [X] Importante.  [ ] Desejável.

O sistema deve permitir incluir um novo usuário, armazenando suas informações de nome de usuário, e-mail e senha de forma segura.

> Entradas e Pré-Condições: O ator deverá preencher os seguintes campos obrigatórios: e-mail, nome de usuário e senha.

> Saídas e Pós-Condições: O ator estará cadastrado no sistema. Ele será redirecionado para a página de login.

### 2.1.2. [RF02] Autenticação de usuário
**Prioridade:** [ ] Essencial.  [X] Importante.  [ ] Desejável.

O sistema deve permitir que um usuário autentique sua conta e tenha acesso à sua coleção de jogos.

> Entradas e Pré-Condições: O ator deverá preencher os seguintes campos obrigatórios: nome de usuário e senha.

> Saídas e Pós-Condições: O ator estará logado e será redirecionado ao seu painel principal, com a lista de jogos que possui.

### 2.1.3. [RF03] Incluir jogo à coleção
**Prioridade:** [X] Essencial.  [ ] Importante.  [ ] Desejável.

O sistema deve permitir que um usuário adicione um jogo à sua coleção. Isto pode ser feito por meio de uma busca via API do [IGDB](https://api-docs.igdb.com/).

> Entradas e Pré-Condições: O ator logado deverá preencher os seguintes campos obrigatórios: título do jogo e plataforma. Os campos opcionais podem ser preenchidos: um checkbox caso o jogo seja físico, a data de compra, o valor de compra e um marcador para adicionar a uma lista específica do usuário.

> Saídas e Pós-Condições: O jogo será adicionado à coleção e à lista de jogos.

### 2.1.4. [RF04] Visualizar jogo da coleção
**Prioridade:** [X] Essencial.  [ ] Importante.  [ ] Desejável.

O sistema deve permitir que um usuário visualize os detalhes de um jogo da sua coleção. Serão vistos os dados cadastrados e os dados específicos do jogo disponíveis on-line. Isto pode ser feito por meio de uma busca via API do [IGDB](https://api-docs.igdb.com/).

> Entradas e Pré-Condições: O ator logado poderá ver os detalhes de um jogo adicionado à coleção ao selecioná-lo na lista.

> Saídas e Pós-Condições: O ator será redirecionado à página de detalhes do jogo.

### 2.1.5. [RF05] Alterar jogo da coleção
**Prioridade:** [X] Essencial.  [ ] Importante.  [ ] Desejável.

O sistema deve permitir que um usuário altere os dados de um jogo à sua coleção.

> Entradas e Pré-Condições: O ator logado deverá preencher os seguintes campos opcionais: a data de compra, o valor de compra e um marcador para adicionar a uma lista específica do usuário.

> Saídas e Pós-Condições: O jogo será atualizado na coleção e na lista de jogos.

### 2.1.6. [RF06] Excluir jogo da coleção
**Prioridade:** [X] Essencial.  [ ] Importante.  [ ] Desejável.

O sistema deve permitir que um usuário remova um jogo da sua coleção.

> Entradas e Pré-Condições: O ator logado deverá confirmar a remoção do jogo.

> Saídas e Pós-Condições: O jogo será removido da coleção e da lista de jogos.

## 2.2. Requisitos de interface
Definir como o software interage com as pessoas, com o hardware do sistema, com outros sistemas e
com outros produtos. Detalhar os aspectos das interfaces do produto (normalmente é feito um esboço
das interfaces, levantado através de um protótipo ou de estudos em papel; são também detalhadas as
interfaces com outros sistemas e componentes de sistemas). É obrigatório o desenho das telas
referentes às principais funcionalidades do produto.

## 2.3. Atributos de qualidade
Descrever os requisitos de desempenho (velocidade a de processamento, tempo de resposta, etc.) e
outros aspectos considerados necessários a para que o produto atinja a qualidade desejada (por exemplo
portabilidade, manutenibilidade, confiabilidade, etc.). Finalmente, classificar e rever os requisitos,
estabelecendo prioridades (obrigatório, desejável ou opcional).

## 2.4. Características dos usuários
Descrever as características gerais dos usuários do produto, incluindo o nível educacional, a
experiência e os conhecimentos técnicos.

## 2.5. Restrições
Enumerar as restrições impostas pela aplicação, tais como padrões, linguagem de implementação,
ambientes operacionais e limites de recursos.

## 2.6. Suposições e dependências
Listar todos os fatores que afetam os requisitos da especificação. Esses fatores não são restrições ao
projeto do sistema, mas sim mudanças que podem afetar os requisitos. Por exemplo, um suposição
pode ser que a aplicação será instalada em um sistema operacional específico. Se, este sistema
operacional não for disponível, isso poderia afetar os requisitos.

# 3. Anexo
Citar todos os recursos e técnicas utilizados para a extração de requisitos, assim como as questões
feitas, o nome das pessoas, empresas, telefones e datas de contato.

# Referências
1. G.Kotonya e I.Sommerville. Requirements engineering – processes and techniques. Editora John. Wiley and Sons – 2002.
2. IEEE 830-1998 Recommended Practice for Software Requirements Specification. Acesso em: [http://ieeexplore.ieee.org/iel4/5841/15571/00720574.pdf?tp=&isnumber=15571&arnumber=720574](http://ieeexplore.ieee.org/iel4/5841/15571/00720574.pdf?tp=&isnumber=15571&arnumber=720574)
3. A. Carvalho. Documento de especificação de requisitos. Acesso em: [http://www.ic.unicamp.br/~ariadne/inf301/modulo2-v.pdf](http://www.ic.unicamp.br/~ariadne/inf301/modulo2-v.pdf)
4. W.P.P. Filho. Engenharia de software – fundamentos, métodos e padrões. 2ªed. Editora LTC - 2003
5. Modelo de documento de especificação de requisitos. Profa. Cecília M.F. Rubira. Engenharia de Software - Instituto de Computação - UNICAMP. Acesso em: [https://moodle.unesp.br/pluginfile.php/25063/mod_resource/content/1/ModeloinstrucoesDocReq.pdf](https://moodle.unesp.br/pluginfile.php/25063/mod_resource/content/1/ModeloinstrucoesDocReq.pdf)
6. Documento de Requisitos do Sistema - Modulo de Avaliação Acadêmica no Siga Ensino. Felipe Rooke da Silva - UFJF, 2016. Acesso em: [https://www2.ufjf.br/diavi//files/2016/07/DocumentosdeRequisitosdoSistema.pdf](https://www2.ufjf.br/diavi//files/2016/07/DocumentosdeRequisitosdoSistema.pdf)