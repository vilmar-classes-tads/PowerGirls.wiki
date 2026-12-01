<!-- obsidian --><p><strong>ID:</strong> CT-04</p>
<p><strong>Título:</strong> Atribuição automática de perfis de acordo com a categoria do servidor.</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>O sistema deve estar disponível.<br>
</li>
<li>Os usuários utilizados nos testes ainda não devem estar cadastrados.<br>
</li>
</ul>
<p><strong>Dados:</strong></p>

Usuário | Categoria | Perfil esperado
-- | -- | --
Usuário A | DOCENTE | ROLE_COORDENADOR
Usuário B | TECNICO_ADMINISTRATIVO | ROLE_TECNICO_ADMINISTRATIVO


<p><strong>Técnica de teste:</strong> PE — classes de equivalência por categoria de servidor.</p>
<p><strong>Situação:</strong> Implementado.</p>