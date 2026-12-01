<p><strong>ID:</strong> CT-16</p>
<p><strong>Título:</strong> Impedir que um coordenador edite projetos de outros autores.</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>Devem existir dois coordenadores cadastrados.<br>
</li>
<li>Cada coordenador deve possuir pelo menos um projeto.<br>
</li>
<li>Os usuários devem estar autenticados.<br>
</li>
</ul>
<p><strong>Dados:</strong></p>

Usuário | Projeto | Operação
-- | -- | --
Coordenador A | Projeto A | Editar
Coordenador A | Projeto B | Tentar editar


<p><strong>Técnica de teste:</strong> PE — classes de projetos próprios e de outros autores.</p>
<p><strong>Situação:</strong> Implementado.</p>