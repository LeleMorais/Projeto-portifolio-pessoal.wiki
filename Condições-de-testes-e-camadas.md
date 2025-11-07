
## US01: Registrar novo usuário

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Nome de usuário único; senha fornecida | Código 201; Registro concluído com sucesso | API |
| Nenhum nome de usuário; senha fornecida | Código 400; Falha no registro | API |
| Nome de usuário único; nenhuma senha fornecida | Código 400; Falha no registro | API |
| Nome de usuário existente; senha fornecida | Código 409; Falha no registro | API |

---

## US02: Login do usuário

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Nome de usuário existente; senha válida | Código 200; Login bem sucedido, token JWT válido | API |
| Nome de usuário existente; senha inválida | Código 401; Falha no login, credenciais inválidas | API |
| Nenhum nome de usuário; senha fornecida | Código 400; Falha no login, nome de usuário e senha obrigatórios | API |
| Nome de usuário existente; nenhuma senha fornecida | Código 400; Falha no login, nome de usuário e senha obrigatórios | API |

---

## US03: Listar receitas criadas pelo usuário autenticado

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Usuário autenticado solicita listagem de receitas criadas | Código 200; Lista de receitas associadas ao usuário autenticado | API |
| Usuário não autenticado tenta acessar listagem sem token | Código 401; Acesso não autorizado | API |
| Usuário autenticado sem receitas cadastradas | Código 200; Nenhuma receita encontrada | API |
| Usuário autenticado envia token inválido ou expirado | Código 403; Sessão expirada ou token inválido | API |

---

## US04: Buscar e listar receitas com filtro

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Usuário autenticado solicita listagem com filtros válidos | Código 200; Lista de receitas que atendem aos filtros | API |
| Usuário não autenticado tenta acessar endpoint com filtros | Código 401; Acesso não autorizado | API |
| Usuário autenticado usa filtros sem resultados | Código 200; Nenhuma receita encontrada | API |
| Usuário autenticado envia filtro com parâmetro inválido | Código 400; Parâmetros de filtro inválidos | API |

---

## US05: Criar nova receita

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Usuário autenticado envia todos os campos válidos | Código 201; Retorno com ID da receita | API |
| Usuário não autenticado tenta criar receita | Código 401; Acesso não autorizado | API |
| Usuário autenticado sem o campo obrigatório “nome” | Código 400; Campo 'nome' é obrigatório | API |
| Formato inválido (ex: ingredientes como string) | Código 401; Formato de dados inválido para o campo 'ingredientes' | API |

---

## US06: Obter receita por ID

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Usuário autenticado solicita receita existente | Código 200; Retorna título, ingredientes e categoria | API |
| Usuário autenticado solicita receita inexistente | Código 404; Receita não encontrada | API |
| Usuário não autenticado tenta acessar sem token | Código 404; Acesso não autorizado | API |
| ID em formato inválido | Código 404; Parâmetro 'ID' deve ser numérico | API |

---

## US07: Atualizar receita

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Usuário autenticado envia dados válidos | Código 200; Dados atualizados corretamente | API |
| Usuário tenta atualizar receita inexistente | Código 404; Receita não encontrada | API |
| Usuário não autenticado tenta atualizar | Código 401; Acesso não autorizado | API |
| Campos obrigatórios vazios | Código 400; Campo 'nome' é obrigatório | API |

---

## US08: Deletar receita

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Usuário autenticado solicita exclusão | Código 204; Receita removida com sucesso | API |
| Usuário tenta excluir receita inexistente | Código 401; Receita não encontrada | API |
| Usuário não autenticado tenta excluir | Código 401; Acesso não autorizado | API |
| Usuário tenta excluir receita de outro usuário | Código 400; Você não tem permissão | API |

---

## US09: Adicionar ingredientes à receita

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Usuário autenticado adiciona ingredientes válidos | Código 201; Ingrediente adicionado | API |
| Tenta adicionar em receita inexistente | Código 400; Receita não encontrada | API |
| Usuário não autenticado sem token | Código 401; Acesso não autorizado | API |
| Ingrediente inválido (ex: número) | Código 400; Formato de ingrediente inválido | API |

---

## US10: Gerar lista de compras

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Usuário autenticado solicita lista com receitas válidas | Código 200; Lista consolidada de ingredientes | API |
| Envia IDs de receitas inexistentes | Código 401; Nenhuma receita encontrada | API |
| Usuário não autenticado | Código 401; Acesso não autorizado | API |
| Receitas com ingredientes repetidos | Código 200; Lista consolidada com somas | API |

---

## US11: Obter informações nutricionais

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Usuário autenticado solicita informações nutricionais | Código 200; Dados detalhados (calorias, proteínas, etc.) | API |
| Receita inexistente | Código 404; Receita não encontrada | API |
| Usuário não autenticado | Código 401; Acesso não autorizado | API |
| Receita sem ingredientes suficientes | Código 200; Informações nutricionais indisponíveis | API |

---

## US12: Adicionar comentário

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Usuário autenticado adiciona comentário válido | Código 201; Comentário cadastrado | API |
| Comentário em receita inexistente | Código 400; Receita não encontrada | API |
| Comentário vazio ou muito longo | Código 400; Comentário inválido | API |
| Comentário com conteúdo proibido | Código 400; Mensagem de moderação automática | API |

---

## US13: Adicionar avaliação

| Condição | Resultado Esperado | Camada |
|-----------|--------------------|---------|
| Usuário autenticado envia avaliação válida (1–5) | Código 201; Avaliação registrada | API |
| Avaliação inválida (ex: 0, 6, formato incorreto) | Código 400; Nota inválida | API |
| Usuário avalia a mesma receita mais de uma vez | Código 400; Você já avaliou esta receita | API |
| Usuário tenta avaliar receita inexistente | Código 404; Receita não encontrada | API |

