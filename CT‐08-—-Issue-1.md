<!-- obsidian --><p><strong>ID:</strong> CT-08</p>
<p><strong>Título:</strong> Validação dos períodos de submissão e avaliação de editais.</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>O sistema deve estar disponível.<br>
</li>
<li>O usuário deve possuir permissão para cadastrar editais.<br>
</li>
<li>Os demais campos obrigatórios devem estar preenchidos corretamente.<br>
</li>
</ul>
<p><strong>Dados:</strong></p>

Cenário | Data inicial | Data final | Resultado esperado
-- | -- | -- | --
Submissão inválida (PE) | 21/12/2026 | 20/12/2026 | Cadastro rejeitado
Avaliação inválida (PE) | 31/12/2026 | 30/12/2026 | Cadastro rejeitado
Submissão válida (AVL) | 19/12/2026 | 20/12/2026 | Cadastro aceito
Submissão no limite (AVL) | 20/12/2026 | 20/12/2026 | Conforme regra de negócio
Submissão acima do limite (AVL) | 21/12/2026 | 20/12/2026 | Cadastro rejeitado
Avaliação no limite (AVL) | 30/12/2026 | 30/12/2026 | Conforme regra de negócio


<p><strong>Técnicas de teste:</strong> PE e AVL.</p>
<p><strong>Situação:</strong> Os cenários de PE para datas invertidas estão implementados. Os cenários adicionais de AVL estão documentados e pendentes de implementação e execução.</p>