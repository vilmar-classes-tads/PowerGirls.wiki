<!-- obsidian --><p><strong>ID:</strong> CT-19</p>
<p><strong>Título:</strong> Restringir funcionalidades de projetos conforme a categoria do servidor.</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>Devem existir usuários das categorias DOCENTE e TECNICO_ADMINISTRATIVO.<br>
</li>
<li>Os usuários devem estar cadastrados e autenticados.<br>
</li>
<li>O sistema deve estar disponível.<br>
</li>
</ul>
<p><strong>Dados:</strong></p>

Categoria | Funcionalidade | Resultado esperado
-- | -- | --
TECNICO_ADMINISTRATIVO | Cadastro de projetos | Acesso negado
TECNICO_ADMINISTRATIVO | Edição de projetos | Acesso negado
DOCENTE | Cadastro de projetos | Acesso permitido
DOCENTE | Edição de projetos | Acesso permitido, conforme o status do projeto


<p><strong>Técnica de teste:</strong> PE — classes de usuários autorizados e não autorizados.</p>
<p><strong>Situação:</strong> Implementado.</p>