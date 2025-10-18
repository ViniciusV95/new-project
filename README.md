# Projetos de Programação Web para Back-end

Este repositório contém os projetos desenvolvidos como parte das atividades práticas de Programação Web para Back-end, conforme detalhado no relatório.

## Estrutura do Repositório

O repositório está organizado em pastas separadas para cada atividade:

- `Atividade1/`: Contém o projeto de currículo online desenvolvido com HTML5 e CSS3.
- `Atividade2/`: Contém o formulário de contato desenvolvido com JavaServer Faces (JSF).
- `Atividade3/`: Contém a implementação de ManagedBean e lista de usuários com JSF.

## Como Executar os Projetos

### Atividade 1: Currículo Web (HTML5 e CSS3)

Este projeto é uma página web estática. Para visualizá-lo:

1. Navegue até a pasta `Atividade1/webapp/`.
2. Abra o arquivo `index.html` em seu navegador de preferência.

### Atividade 2: Formulário de Contato (JSF)

Este é um projeto JSF e requer um servidor de aplicação Java (como WildFly ou Apache Tomcat) configurado com suporte a JSF. Certifique-se de ter a biblioteca `javax.faces-2.3.0.jar` no `WEB-INF/lib` do seu projeto.

1. Importe a pasta `Atividade2` como um projeto web dinâmico no Eclipse (ou sua IDE Java de preferência).
2. Adicione a biblioteca `javax.faces-2.3.0.jar` ao `WEB-INF/lib` do projeto.
3. Configure um servidor de aplicação (ex: WildFly) e adicione o projeto a ele.
4. Inicie o servidor e acesse `http://localhost:8080/Atividade2/formulario.xhtml` (a porta e o contexto podem variar dependendo da sua configuração).

### Atividade 3: ManagedBean e Lista de Usuários (JSF)

Similar à Atividade 2, este projeto também é JSF e requer um servidor de aplicação Java.

1. Importe a pasta `Atividade3` como um projeto web dinâmico no Eclipse.
2. Adicione a biblioteca `javax.faces-2.3.0.jar` ao `WEB-INF/lib` do projeto.
3. Configure um servidor de aplicação e adicione o projeto a ele.
4. Inicie o servidor e acesse `http://localhost:8080/Atividade3/cadastro.xhtml` (a porta e o contexto podem variar).

## Observações

- Os caminhos dos arquivos CSS nos projetos JSF (`h:outputStylesheet library="_css" name="main.css"`) assumem que a pasta `_css` está dentro da pasta `resources` do projeto web. Certifique-se de que a estrutura de pastas esteja correta (`webapp/resources/_css/main.css`).
- Para os projetos JSF, você precisará de um ambiente de desenvolvimento Java (JDK) e uma IDE como o Eclipse com as ferramentas de desenvolvimento web instaladas.
