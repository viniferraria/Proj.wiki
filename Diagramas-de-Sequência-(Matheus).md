<h4>Caso de Uso Cadastra Convivente - Funcionário</h4>
<table style="width:100%">
    <tr>
        <th>Identificador</th>
        <th><strong>UC001</strong></th>
    </tr>
    <tr>
        <td>Nome</td>
        <td><strong>Cadastra Convivente<strong></td>
    </tr>
    <tr>
        <td>Atores</td>
        <td>Funcionário</td>
    </tr>
    <tr>
        <td>Sumário</td>
        <td>Realiza o cadastro do convivente no sistema da ONG, emite a carteira de identificação e gera o QR code</td>
    </tr>
    <tr>
        <td>Complexidade</td>
        <td>Alta</td>
    </tr>
    <tr>
        <td>Regras de Negócio</td>
        <td>RN1 e RN2</td>
    </tr>
    <tr>
        <td>Pré-condições</td>
        <td>Nome, Nome da Mãe e nascimento</td>
    </tr>
    <tr>
        <td>Pós-condições</td>
        <td>Cadastro realizado com emissão da carteirinha de identificação e geração do QR Code</td>
    </tr>
    <tr>
        <td>Pontos de Inclusão</td>
        <td>Emite a carteirinha de identificação</td>
    </tr>
    <tr>
        <td>Pontos de Extensão</td>
        <td>Não há</td>
    </tr>
</table>
<br>

<table style="width:100%">
    <tr>
        <th colspan="2">Fluxo Principal</th>
    </tr>
    <tr>
        <td><strong>Ações do Ator</strong></td>
        <td><strong>Ações do Sistema</strong></td>
    </tr>
    <tr>
        <td><strong>1.</strong>Funcionário recolhe as informações do não-associado</td>
        <td><strong>3.</strong>Sistema busca e valida através das informações inseridas se já existe um convivente cadastrado com essas
            informações</td>
    </tr>
    <tr>
        <td><strong>2.</strong>Funcionário preenche os campos com as informações do não-associado</td>
        <td><strong>4.</strong>Sistema concluí o cadastro</td>
    </tr>
    <tr>
        <td></td>
        <td><strong>5.</strong>Sistema armazena os dados</td>
    </tr>
    <tr>
        <td></td>
        <td><strong>6.</strong>Sistema emite a carteirinha de identificação</td>
    </tr>
    <tr>
        <td></td>
        <td><strong>7.</strong>Sistema gera o QR code</td>
    </tr>
    <tr>
        <td><strong>8.</strong>Funcionário entrega a carteirinha e QR code ao Convivente</td>
        <td></td>
    </tr>
</table>
<h4> Diagrama de Sequência - Fluxo Principal</h4>

![Diagrama de Sequência - Fluxo Principal](https://user-images.githubusercontent.com/37910467/69013139-8ec26580-095b-11ea-8c1e-4a29ac6a6fbb.jpg)

<br>

<table style="width:100%">
    <tr>
        <th colspan="2">Fluxo Alternativo - Passo 3 - Convivente já cadastrado</th>
    </tr>
    <tr>
        <td><strong>Ações do Ator</strong></td>
        <td><strong>Ações do Sistema</strong></td>
    </tr>
    <tr>
        <td></td>
        <td><strong>3.</strong>Sistema informa que já existe um convivente cadastrado com essas informações</td>
    </tr>
    <tr>
        <td><strong></strong></td>
        <td><strong>4.</strong>Sistema volta para a tela de cadastro e solicita novas informações</td>
    </tr>
</table>

<h4>Diagrama de sequência - Fluxo Alternativo - Passo 3 - Convivente já cadastrado</h4>

![Fluxo Alternativo - Passo 3 - Convivente já cadastrado](https://user-images.githubusercontent.com/37910467/69013199-40619680-095c-11ea-9b34-93a70d2686e5.jpg)

<br>

<table style="width:100%">
    <tr>
        <th colspan="2">Fluxo Alternativo - Passo 3 - Não foram preenchidas todas as informações necessárias</th>
    </tr>
    <tr>
        <td><strong>Ações do Ator</strong></td>
        <td><strong>Ações do Sistema</strong></td>
    </tr>
    <tr>
        <td></td>
        <td><strong>3.</strong>Sistema informa que estão faltando informações para concluir o cadastro</td>
    </tr>
    <tr>
        <td><strong></strong></td>
        <td><strong>4.</strong>Sistema retorna para tela de cadastro e destaca as informações necessárias que não foram preenchidas</td>
    </tr>
    <tr>
        <td><strong>5.</strong>Funcionário preenche as informações que ficaram faltando</td>
        <td><strong>6.</strong>Sistema continua no passo 3</td>
    </tr>
</table>

<h4>Diagrama de Sequência - Fluxo Alternativo - Passo 3 - Não foram preenchidas todas as informações necessárias</h4>

![Fluxo Alternativo - Passo 3 - Não foram preenchidas todas as informações necessárias](https://user-images.githubusercontent.com/37910467/69013127-60448a80-095b-11ea-8da0-5b167258938c.jpg)

<br>
<h4>Diagrama de caso de Uso - Cadastra Convivente</h4>

![Diagrama de Caso de Uso Cadastrar Convivente](https://user-images.githubusercontent.com/37910467/69014806-df8e8a00-096c-11ea-9a26-5a5956881b04.jpg)

<br>
<h4>Diagrama de Classes do Projeto</h4>

![Diagrama de classes do Projeto](https://user-images.githubusercontent.com/37910467/69014792-bbcb4400-096c-11ea-9a5c-ba9c6d54756b.jpg)
