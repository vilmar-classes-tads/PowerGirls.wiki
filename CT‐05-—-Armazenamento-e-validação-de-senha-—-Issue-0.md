<!-- obsidian --><p><strong>ID:</strong> CT-05</p>
<p><strong>Título:</strong> Armazenamento seguro e validação de senhas dos usuários.</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>O sistema deve estar disponível.<br>
</li>
<li>Deve ser possível cadastrar um usuário.<br>
</li>
</ul>
<p><strong>Dados:</strong></p>

Campo | Valor
-- | --
Senha cadastrada | senha123
Senha correta para validação | senha123
Senha incorreta para validação | senha456
Algoritmo esperado | PBKDF2-SHA256


<p><strong>Técnica de teste:</strong> PE — classes de senhas corretas e incorretas.</p>
<p><strong>Situação:</strong> Implementado.</p>