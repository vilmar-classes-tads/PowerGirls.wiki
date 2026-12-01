<p><strong>ID:</strong> CT-27</p>
<p><strong>Título:</strong> Restringir a visualização de projetos conforme os status pertinentes à etapa de atuação do gestor ou diretor.</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>Devem existir projetos em diferentes status.<br>
</li>
<li>Devem existir usuários com perfis administrativos associados a campi.<br>
</li>
<li>As etapas e os status permitidos para cada perfil devem estar definidos nas regras de negócio.<br>
</li>
</ul>
<p><strong>Dados:</strong></p>

Projeto | Status
-- | --
Projeto A | RASCUNHO
Projeto B | SUBMETIDO
Projeto C | EM_CORRECAO
Projeto D | Outro status válido no sistema


<p><strong>Técnica de teste:</strong> PE — classes de projetos com status pertinentes e não pertinentes à etapa administrativa.</p>
<p><strong>Situação:</strong> Pendente de implementação.</p>
<p><strong>Observação:</strong> Os status específicos permitidos para cada perfil devem ser definidos antes da implementação dos testes, pois a Issue 4 ainda não detalha essa correspondência.</p>