<h4>Caso de Uso Registra utilização do serviço - Funcionário</h4>
<table style="width:100%">
    <tr>
        <th>Identificador</th>
        <th><strong>UC002</strong></th>
    </tr>
    <tr>
        <td>Nome</td>
        <td>Registra utilização do serviço</td>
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

***
<table>
<tr>
      <th colspan="2">Fluxo Principal</th>
</tr>
<tr>
   <th>Ações do ator</th>
   <th>Ações do sistema</th>
</tr>
<tr>
   <td>1. Funcionário realiza a leitura do QR Code da carteirinha do associado.</td>
   <td>2. Sistema procura pelo código no sistema.</td>
</tr>

<tr>
   <td></td>
   <td>3. Sistema encontra associado.</td>
</tr>

<tr>
   <td></td>
   <td>4. Sistema verifica se associado possui disponibilidade para o serviço.</td>
</tr>

<tr>
   <td></td>
   <td>5. Sistema verifica se associado possui restrições.</td>
</tr>

<tr>
   <td></td>
   <td>6. Sistema diminui a quantidade disponível do serviço e atribui o limite ao associado.</td>
</tr>
</table>

![sequencia](https://user-images.githubusercontent.com/39192461/69015475-f7690c80-0972-11ea-9740-e7dbcc7e4a67.png)

***
<table>
<tr>
      <th colspan="2">Fluxo Alternativo - Associado sem carteirinha</th>
</tr>
<tr>
   <th>Ações do ator</th>
   <th>Ações do sistema</th>
</tr>
<tr>
   <td>1. Funcionário realiza a busca do associado através do nome.</td>
   <td>2. Sistema procura pelo nome no sistema.</td>
</tr>

<tr>
   <td></td>
   <td>3. Sistema encontra associado.</td>
</tr>

<tr>
   <td></td>
   <td>4. Sistema continua no passo 4.</td>
</tr>
</table>

![diagrama2](https://user-images.githubusercontent.com/39192461/69015193-6ee96c80-0970-11ea-9d76-dd16886dcfe2.png)

***
<table>
<tr>
      <th colspan="2">Fluxo Alternativo - Convivente não é associado</th>
</tr>
<tr>
   <th>Ações do ator</th>
   <th>Ações do sistema</th>
</tr>
<tr>
   <td>1. Funcionário passa para o sistema o serviço que foi consumido.</td>
   <td>2. Sistema diminui a quantidade disponível do serviço consumido.</td>
</tr>

</table>

![diagrama3](https://user-images.githubusercontent.com/39192461/69013088-05ab2e80-095b-11ea-9183-40039ac880ba.png)

***
![dominio](https://user-images.githubusercontent.com/39192461/69015442-8f1a2b00-0972-11ea-9529-cd9a05ccfd18.png)


