<!-- obsidian --><p><strong>ID:</strong> CT-02</p>
<p><strong>Título:</strong> Validação de campos obrigatórios e informações inválidas.</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>O sistema deve estar disponível.<br>
</li>
<li>O usuário deve estar na tela de cadastro.<br>
</li>
</ul>
<p><strong>Dados:</strong></p>

Campo | Entrada inválida
-- | --
Nome completo | Vazio
CPF | 123
E-mail | email-invalido
Senha | 12345
Campus | Vazio
Área de formação | Vazio
Titulação | Vazio


<p><strong>Técnica de teste:</strong> PE — classes de entradas inválidas.</p>
<p><strong>Situação:</strong> Implementado.</p>