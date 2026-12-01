<p><strong>ID:</strong> CT-28</p>
<p><strong>Título:</strong> Permitir que usuários administrativos autorizados realizem download de anexos e planos de trabalho mesmo sem serem autores do projeto.</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>Deve existir um projeto com arquivos anexados e planos de trabalho cadastrados.<br>
</li>
<li>O usuário deve possuir um perfil administrativo autorizado.<br>
</li>
<li>O usuário não deve ser o autor do projeto.<br>
</li>
</ul>
<p><strong>Dados:</strong></p>

Campo | Valor
-- | --
Projeto | Projeto de inclusão digital
Arquivo anexado | documento.pdf
Plano de trabalho | plano_bolsista.pdf
Usuário | Administrador ou gestor autorizado
Autoria do projeto | Outro coordenador


<p><strong>Técnica de teste:</strong> PE — classes de usuários autores e não autores, com permissões distintas.</p>
<p><strong>Situação:</strong> Pendente de implementação.</p>