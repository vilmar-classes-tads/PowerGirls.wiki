<!-- obsidian --><p><strong>ID:</strong> CT-23</p>
<p><strong>Título:</strong> Adicionar planos de trabalho e validar o limite máximo permitido por projeto.</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>Deve existir um projeto cadastrado.<br>
</li>
<li>O usuário deve possuir permissão para gerenciar os planos de trabalho.<br>
</li>
<li>O projeto deve permitir alterações nos planos.<br>
</li>
</ul>
<p><strong>Dados:</strong></p>

Cenário | Quantidade de planos | Resultado esperado
-- | -- | --
Inclusão válida | 1 plano | Permitida
Limite inferior | 3 planos | Permitida
Limite máximo | 4 planos | Permitida
Acima do limite | 5 planos | Rejeitada


<p><strong>Técnicas de teste:</strong> PE e AVL.</p>
<p><strong>Situação:</strong> Pendente de implementação.</p>
<p><strong>Observação:</strong> O limite máximo de quatro planos é uma regra expressa da Issue 3. A inclusão de exatamente quatro planos deve ser permitida, enquanto a tentativa de inclusão do quinto deve ser rejeitada.</p>