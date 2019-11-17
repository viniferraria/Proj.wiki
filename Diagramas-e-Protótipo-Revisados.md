<h4><strong>Regras de Negócio</strong></h4>
<table style="width:100%">
    <tr>
        <th>Número</th>
        <th>Regra de Negócio</th>
    </tr>
    <tr>
        <td>RN1</td>
        <td>Para cadastrar um novo associado é obrigatório que o mesmo apresente seu nome, nome da mãe e nascimento e passe por um processo de triagem onde é realizado o PIA</td>
    </tr>
    <tr>
        <td>RN2</td>
        <td>Não deve ser utilizado o nome "convidado" para aqueles que não estão cadastrados na ONG ou não desejam se cadastrar, uma vez que esse nome remete outro significado</td>
    </tr>
    <tr>
        <td>RN3</td>
        <td>Os associados e não associados só podem repetir o almoço e/ou café da manhã caso tenham refeições sobrando ou caso as refeições reservadas para o SEAS não sejam retiradas</td>
    </tr>
    <tr>
        <td>RN4</td>
        <td>Na utilização dos serviços haverá um atendimento prioritário para aqueles que estiverem na fila preferencial</td>
    </tr>
    <tr>
        <td>RN5</td>
        <td>Somente os associados tem acesso à biblioteca e os livros alugados precisam ser devolvidos até o fim do dia, caso os mesmos não sejam devolvidos os associados terão seu acesso bloqueado por um tempo determinado pela ONG</td>
    </tr>
    <tr>
        <td>RN6</td>
        <td>A ONG fará a lista de quem vai dormir somente se a relação dos centros de acolhimento enviada pela Prefetura tiver vagas</td>
    </tr>
    <tr>
        <td>RN7</td>
        <td>Todos associados e não associados podem usufruir das doações recebidas, porém para toda doação retirada precisa armazenar quem pegou para posteriormente enviar um feedback para os doadores</td>
    </tr>
    <tr>
        <td>RN8</td>
        <td>Em caso de agressões e/ou casos extremos o associado terá uma restrição aplicada a seu acesso e a todos os serviços disponibilizados pela ONG, junto à restrição devem ser armazenados o motivo e o tempo da restrição</td>
    </tr>
</table>
<br></br>
<h4>Caso de Uso Cadastrar Convivente - Funcionário</h4>
<table style="width:100%">
    <tr>
        <th>Identificador</th>
        <th><strong>UC001</strong></th>
    </tr>
    <tr>
        <td>Nome</td>
        <td><strong>Cadastrar Convivente<strong></td>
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
<br></br>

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
        <td><strong>4.</strong>Sistema volta a tela de cadastro e solicita novas informações</td>
    </tr>
</table>
<br></br>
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
        <td><strong>6.</strong>Sistema continua no passo 4</td>
    </tr>
</table>

<br></br>
<h4>Caso de Uso Registrar utilização do serviço - Funcionário</h4>
<table style="width:100%">
    <tr>
        <th>Identificador</th>
        <th><strong>UC002</strong></th>
    </tr>
    <tr>
        <td>Nome</td>
        <td>Registrar utilização do serviço</td>
    </tr>
    <tr>
        <td>Atores</td>
        <td>Funcionário</td>
    </tr>
    <tr>
        <td>Sumário</td>
        <td>Permite o acesso do associado e/ou não associado aos serviços da ONG, no caso do asssociado é realizado a leitura do QR Code fazendo com que a quantidade de vagas diminua, enquanto no caso do não associado o registro da utilização é realizando manualmente assim como à redução na quantidade de vagas disponíveis para o serviço</td>
    </tr>
    <tr>
        <td>Complexidade</td>
        <td>Alta</td>
    </tr>
    <tr>
        <td>Regras de Negócio</td>
        <td>RN3, RN4 e RN8</td>
    </tr>
    <tr>
        <td>Pré-condições</td>
        <td>É necessário que o associado não tenha nenhum tipo de restrição</td>
    </tr>
    <tr>
        <td>Pós-condições</td>
        <td>Liberado o acesso para o associado/não associado para os serviços disponibilizados pela ONG</td>
    </tr>
    <tr>
        <td>Pontos de Inclusão</td>
        <td>Decresce a quantidade de vagas disponíveis</td>
    </tr>
    <tr>
        <td>Pontos de Extensão</td>
        <td>Realiza leitura de QR Code</td>
    </tr>
</table>





<br></br>
<h4>Caso de Uso Prover Biblioteca - Funcionário</h4>
<table style="width:100%">
    <tr>
        <th>Identificador</th>
        <th><strong>UC003</strong></th>
    </tr>
    <tr>
        <td>Nome</td>
        <td><strong>Prover Biblioteca</strong></td>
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