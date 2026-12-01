<!-- obsidian --><p><strong>ID:</strong> CT-03</p>
<p><strong>Título:</strong> Impedir o cadastro de usuários com CPF ou e-mail duplicados.</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>O sistema deve estar disponível.<br>
</li>
<li>Deve existir um usuário previamente cadastrado.<br>
</li>
<li>O CPF e o e-mail utilizados devem pertencer ao usuário existente.<br>
</li>
</ul>
<p><strong>Dados:</strong></p>

Campo | Usuário existente | Nova tentativa
-- | -- | --
CPF | 123.456.789-09 | 12345678909
E-mail | maria@ifpe.edu.br | MARIA@IFPE.EDU.BR


<p><strong>Técnica de teste:</strong> PE — classe de dados duplicados.</p>
<p><strong>Situação:</strong> Implementado.</p>**ID:** CT-03

**Título:** Impedir o cadastro de usuários com CPF ou e-mail duplicados.

**Pré-condições:**

- O sistema deve estar disponível.
    
- Deve existir um usuário previamente cadastrado.
    
- O CPF e o e-mail utilizados devem pertencer ao usuário existente.
    

**Dados:**

|Campo|Usuário existente|Nova tentativa|
|---|---|---|
|CPF|123.456.789-09|12345678909|
|E-mail|[[maria@ifpe.edu.br](mailto:maria@ifpe.edu.br)](mailto:maria@ifpe.edu.br)|[[MARIA@IFPE.EDU.BR](mailto:MARIA@IFPE.EDU.BR)](mailto:MARIA@IFPE.EDU.BR)|

**Passos e resultados esperados:**

|Passo|Ação/Passos|Resultado Esperado|
|---|---|---|
|1|Cadastrar um usuário com CPF e e-mail válidos.|O cadastro deve ser realizado com sucesso.|
|2|Tentar cadastrar outro usuário com o mesmo CPF, mas sem pontuação.|O sistema deve identificar o CPF duplicado e rejeitar o cadastro.|
|3|Tentar cadastrar outro usuário com o mesmo e-mail, utilizando letras maiúsculas.|O sistema deve identificar o e-mail duplicado e rejeitar o cadastro.|
|4|Verificar os registros existentes.|Nenhum usuário duplicado deve ser criado.|

**Técnica de teste:** PE — classe de dados duplicados.

**Situação:** Implementado.