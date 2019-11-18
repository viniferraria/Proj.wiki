<h4>Caso de Uso Provê Biblioteca - Funcionário</h4>
<table style="width:100%">
    <tr>
        <th>Identificador</th>
        <th><strong>UC003</strong></th>
    </tr>
    <tr>
        <td>Nome</td>
        <td><strong>Provê Biblioteca</strong></td>
    </tr>
    <tr>
        <td>Atores</td>
        <td>Funcionário</td>
    </tr>
    <tr>
        <td>Sumário</td>
        <td>Permite o acesso do associado aos livros, administra os empréstimos e devoluções e caso o mesmo não devolva o livro até o final do dia receberá um bloqueio</td>
    </tr>
    <tr>
        <td>Complexidade</td>
        <td>Alta</td>
    </tr>
    <tr>
        <td>Regras de Negócio</td>
        <td>RN5</td>
    </tr>
    <tr>
        <td>Pré-condições</td>
        <td>É necessário que o funcionário tenha acesso ao sistema da biblioteca</td>
    </tr>
    <tr>
        <td>Pós-condições</td>
        <td>Libera acesso do associado aos livros disponibilizados pela ONG, aplica restrição caso haja livros pendentes e permite o empréstimo de livros</td>
    </tr>
    <tr>
        <td>Pontos de Inclusão</td>
        <td>Não há</td>
    </tr>
    <tr>
        <td>Pontos de Extensão</td>
        <td>Registro empréstimo do livro, Extende empréstimo e Registra devolução</td>
    </tr>
</table>
<br></br>
<table style="width:100%">
    <tr>
        <th colspan="2">Fluxo Principal</th>
    </tr>
    <tr>
        <td><strong>Ações do Ator</strong></td>
        <td><strong>Ações do Sistema</strong></td>
    </tr>
    <tr>
        <td><strong>1.</strong>Funcionário seleciona opção de empréstimo do livro</td>
        <td><strong>4.</strong>Sistema valida no cadastro do convivente se ele não tem restrição						
</td>
    </tr>
    <tr>
        <td><strong>2.</strong>Funcionário coloca código do livro						
</td>
        <td><strong>5.</strong>Sistema identifica nome do livro</td>
    </tr>
    <tr>
        <td><strong>3.</strong>Funcionário digita nome do convivente que deseja pegar o livro</td>
        <td><strong>6.</strong>Sistema verifica disponibilidade do livro</td>
    </tr>
    <tr>
        <td><strong></strong></td>
        <td><strong>7.</strong>Sistema gera data de devolução</td>
    </tr>
    <tr>
        <td><strong>8.</strong>Funcionário entrega livro ao convivente</td>
        <td><strong></strong></td>
    </tr>
</table><br><br>



<table style="width:100%">
    <tr>
        <th colspan="2">Fluxo Alternativo - Passo 4 - Convivente tem restrição</th>
    </tr>
    <tr>
        <td><strong>Ações do Ator</strong></td>
        <td><strong>Ações do Sistema</strong></td>
    </tr>
    <tr>
        <td></td>
        <td><strong>4.</strong>Sistema informa que convivente tem restrição</td>
    </tr>
    <tr>
        <td><strong></strong></td>
        <td><strong>5.</strong>Sistema solicita novo nome de convivente</td>
    </tr>
</table><br><br>


<table style="width:100%">
    <tr>
        <th colspan="2">Fluxo Alternativo - Passo 6 - Livro Indisponível</th>
    </tr>
    <tr>
        <td><strong>Ações do Ator</strong></td>
        <td><strong>Ações do Sistema</strong></td>
    </tr>
    <tr>
        <td></td>
        <td><strong>6.</strong>Sistema identifica indisponibilidade do livro</td>
    </tr>
    <tr>
        <td><strong></strong></td>
        <td><strong>7.</strong>Sistema solicita código de um novo livro</td>
    </tr>
</table><br><br>

![diagrama_dominio](https://user-images.githubusercontent.com/39711228/69016415-e32a0d00-097c-11ea-9535-7c6f62f9a4c5.jpg)


![diagrama_sequencia](https://user-images.githubusercontent.com/39711228/69016425-ff2dae80-097c-11ea-9c44-3d82f6e99614.jpg)

![fluxo_alternativo_cliente_restrito](https://user-images.githubusercontent.com/39711228/69016439-14a2d880-097d-11ea-9370-6429165ba3f0.jpg)

![fluxo_alternativo_livro_indisponivel](https://user-images.githubusercontent.com/39711228/69016446-284e3f00-097d-11ea-9405-f708b6371868.jpg)

