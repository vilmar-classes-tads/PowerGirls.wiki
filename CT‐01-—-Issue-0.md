<!-- obsidian --><p><strong>ID:</strong> CT-01</p>
<p><strong>Título:</strong> Cadastro de usuário com informações válidas.</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>O sistema deve estar disponível.<br>
</li>
<li>O usuário ainda não deve estar cadastrado.<br>
</li>
<li>O CPF e o e-mail utilizados devem ser únicos.<br>
</li>
</ul>
<p><strong>Dados:</strong></p>

Campo | Valor
-- | --
Nome completo | Maria da Silva
CPF | 123.456.789-09
E-mail | maria@ifpe.edu.br
Senha | senha123
Categoria | DOCENTE
Campus | Recife
Área de formação | Tecnologia
Titulação | Especialista


<p><strong>Técnica de teste:</strong> PE — classe de entradas válidas.</p>
<p><strong>Situação:</strong> Implementado.</p>**ID:** CT-01

**Título:** Cadastro de usuário com informações válidas.

**Pré-condições:**

- O sistema deve estar disponível.
    
- O usuário ainda não deve estar cadastrado.
    
- O CPF e o e-mail utilizados devem ser únicos.
    

**Dados:**

|Campo|Valor|
|---|---|
|Nome completo|Maria da Silva|
|CPF|123.456.789-09|
|E-mail|[[maria@ifpe.edu.br](mailto:maria@ifpe.edu.br)](mailto:maria@ifpe.edu.br)|
|Senha|senha123|
|Categoria|DOCENTE|
|Campus|Recife|
|Área de formação|Tecnologia|
|Titulação|Especialista|

**Passos e resultados esperados:**

|Passo|Ação/Passos|Resultado Esperado|
|---|---|---|
|1|Acessar a tela de cadastro de usuários.|O formulário de cadastro deve ser apresentado.|
|2|Preencher os campos obrigatórios com informações válidas.|O sistema deve aceitar os dados informados.|
|3|Confirmar o cadastro.|O usuário deve ser cadastrado com sucesso.|
|4|Verificar os dados registrados.|Os dados devem estar armazenados corretamente, com normalização de nome, CPF e e-mail conforme as regras do sistema.|

**Técnica de teste:** PE — classe de entradas válidas.

**Situação:** Implementado.