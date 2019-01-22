O propósito desta página é permitir os usuários experimentem o limarka rapidamente, sem precisar instalar software. 

**NOTA**: Caso você venha a utilizar o limarka provavelmente irá instalá-lo e usá-lo localmente. O método descrito a seguir **NÃO é método mais ágil** apenas agiliza a experimentação do limarka.

> Se não desejar experimentá-lo desta forma pode avançar para próxima seção: [[Instalação Visão Geral]].

**NOTA2**: Se você se interessa por desenvolvimento de aplicações recomendo que siga as instruções deste guia, pois ele apresenta como utilizar o github para hospedar projetos e um servidor de integração contínua para gerar artefatos e publicá-lo no github.

O texto abaixo contém as instruções para experimentar o limarka sem instalar nada.

## Registre-se e faça um login no Github

Caso você ainda não tenha, [crie uma conta no github](https://github.com/join).

## Faça um fork do modelo oficial do limarka

> Acesse [https://github.com/abntex/trabalho-academico-limarka](https://github.com/abntex/trabalho-academico-limarka) e clique em **Fork**. Ou simplesmente [clique aqui](https://github.com/abntex/trabalho-academico-limarka/fork) para realizar o fork.

> Isto irá criar uma cópia (*um fork*) desse repositório no seu espaço, aonde somente você terá permissão para alterar.

![forking](https://user-images.githubusercontent.com/3603111/51504741-54cb1600-1dc1-11e9-881e-bd1d96bafccf.png)

## Crie um token de acesso

> Crie um [token de acesso através desse link](https://github.com/settings/tokens/new). Dê qualquer nome, e marque **repo**. Clique em **Generate Token**.

![token-tcc](https://user-images.githubusercontent.com/3603111/51504921-63fe9380-1dc2-11e9-9e5a-15eff2a82ae5.png)

> Depois copie o token gerado, ele será utilizado mais adiante.

![show-token](https://user-images.githubusercontent.com/3603111/51505006-eedf8e00-1dc2-11e9-9ab7-74520eb69033.png)

## Configure o travis para geração do PDF

> Faça o login [no travis com a conta do github](https://travis-ci.org/signin).
> [Ative o build do repositório do seu fork](https://travis-ci.org/account/repositories)

![ativando-repo](https://user-images.githubusercontent.com/3603111/51505302-8db8ba00-1dc4-11e9-8cee-8469a01d2873.png)

> Clique em Settings (ao lado do repositório) e configure as seguintes variáveis de ambiente:

```yaml
EMAIL: O seu e-mail
NOME: O seu nome completo
TOKEN: Cole o token gerado
PDF: O nome do arquivo PDF que será publicado
```

![env](https://user-images.githubusercontent.com/3603111/51505655-a6c26a80-1dc6-11e9-8e3c-98afcf4428ed.png)

## Gerando o PDF

> Inicie o build do repositório a partir do travis:

![iniciando-build](https://user-images.githubusercontent.com/3603111/51505797-7f1fd200-1dc7-11e9-9a80-6e7d6f3ec9db.png)

> Depois clique em Trigger para iniciar o build:

![iniciar](https://user-images.githubusercontent.com/3603111/51505873-edfd2b00-1dc7-11e9-91ff-a9798aac7a9b.png)

> **Aguarde a geração do PDF**

![aguarde](https://user-images.githubusercontent.com/3603111/51505918-2bfa4f00-1dc8-11e9-92f5-a71187da9d86.png)

### Acessando o PDF

> Clique no ícone do Github para voltar ao seu repositório

![volte-ao-repositorio](https://user-images.githubusercontent.com/3603111/51506013-be025780-1dc8-11e9-9732-65f26c9ea14a.png)

> Clique em **releases**:

![clique-releases](https://user-images.githubusercontent.com/3603111/51506063-23564880-1dc9-11e9-86ce-43e0698f4625.png)

> O PDF do trabalho foi gerado, clique no link para acessá-lo.

![draft](https://user-images.githubusercontent.com/3603111/51506138-77f9c380-1dc9-11e9-9d3a-40f17b3f3d8e.png)

## Editar o texto

> Vá para a página inicial do repositório, clique `trabalho-academico.md` e depois no lápis para editar o arquivo.

![clique-em-trabalho-academico](https://user-images.githubusercontent.com/3603111/51506324-a0ce8880-1dca-11e9-8dba-ffffac959a8d.png)

> Atualize o texto inserindo qualquer coisa, depois clique em **Commit changes**.

![editando](https://user-images.githubusercontent.com/3603111/51506702-6534be00-1dcc-11e9-985f-5bd0e645c89b.png)

## Verifique nova geração

> Volte ao travis, clique em **builds** e perceba que um novo build foi iniciado para geração do PDF.

![build-history](https://user-images.githubusercontent.com/3603111/51506548-93fe6480-1dcb-11e9-9041-46aad3738fd9.png)

> Aguarde a geração do PDF finalizar e depois volte aos releases do repositório. Perceba que um outro PDF foi publicado:

![2-draft](https://user-images.githubusercontent.com/3603111/51506626-f6effb80-1dcb-11e9-9cda-251f9487f7a5.png)

## Verifique as alterações

> Abra o PDF e verifique as alterações.

![pdf](https://user-images.githubusercontent.com/3603111/51506814-e8561400-1dcc-11e9-96f0-2f6e2e06ff7b.png)

# Resumo técnico

> Este processo é mesmo utilizado por desenvolvedores de software. Você configurou um servidor de integração contínua para iniciar um **build** (gerar o PDF) sempre que houver alterações submetidas ao repositório.

> **NOTE**: Caso tenha ficado curioso(a) sobre este processo ele está configurado no arquivo [.travis.yml](https://github.com/abntex/trabalho-academico-limarka/blob/master/.travis.yml). Neste processo utilizamos o [limarka através de uma imagem docker](https://github.com/abntex/limarka/wiki/Limarka-com-Docker), uma forma moderna de distribuir aplicações.

[![Próxima página](imagens/proxima-pagina.png)](Instalação-Visão-Geral)