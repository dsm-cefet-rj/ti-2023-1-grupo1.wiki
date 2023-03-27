# Nome do produto:
Academic Helper

# Propósito:
Providenciar agilidade e conveniência para estudantes com fácil acesso e organização de suas matérias e responsabilidades.

# Business case:
O ensino muitas vezes é limitado tanto pela sua própria complexidade tanto pelas distrações e responsabilidades extracurriculares a qual o aluno é exposto, portanto, na era digital se faz essencial o uso da tecnologia para facilitar o estudo. A plataforma possibilita fácil organização e administração das diferentes aulas e trabalhos dos quais o discente irá participar, permitindo uma experiência conveniente para o aluno tanto no ensino presencial ou a distância.  

# Processo de negócio principal:
O usuário realiza o login, acessa a matéria de preferência, consulta material/lê comunicados/entrega avaliações.

# Entidades:
-Aluno
-Matéria 
-Avaliação

# Casos de uso:
Existem no total 16 casos de uso. 
Criar Conta(C), Editar Conta(RU), Deletar Conta(D), Acessar matéria(R), Criar Matéria(C), Criar categoria da matéria(RU), Deletar Matéria(D), Criar Avaliação(C), Editar Avaliação(RU), Fazer avaliação(RU), Cancelar Tentativa(RU), Deletar Avaliação(D).

# Telas a projetar:
-Tela inicial;
-Tela de login/cadastro;
-Tela de matérias;
-Tela de "sala de aula";
-Tela de avaliação;

# Matriz CRUD
| Caso de Uso |   Aluno   |  Matéria | Avaliação |
| ----------- | --------- | -------- | --------- |
| Criar Conta |C|||
| Editar Conta |RU|||
| Deletar Conta |D|||
| Criar Matéria ||C||
| Acessar Matéria ||R||
| Criar Categoria da Matéria ||RU||
| Deletar Matéria ||D||
| Criar Avaliação |||C|
| Editar Avaliação |||RU|
| Fazer Avaliação |||RU|
| Cancelar Tentativa |||RU|
| Deletar Avaliação |||D|

# Matriz Perfil X Funcionalidade
| Caso de Uso |   Aluno   |  Professor | Administrador |
| ----------- | --------- | -------- | --------- |
| Criar Conta |X|X|X|
| Editar Conta |X|X|X|
| Deletar Conta |X|X|X|
| Criar Matéria ||X|X|
| Acessar Matéria |X|X|X|
| Criar Categoria da Matéria ||X|X|
| Deletar Matéria |||X|
| Criar Avaliação ||X|X|
| Editar Avaliação ||X|X|
| Fazer Avaliação |X||X|
| Cancelar Tentativa |X||X|
| Deletar Avaliação |||X|

# Priorização dos Requisitos
| Caso de Uso |   Prioridade (0=mais imp) |
| ----------- | --------- | 
| Criar Conta |0|
| Criar Matéria |1|
| Criar Categoria da Matéria |2|
| Acessar Matéria |3|
| Criar Avaliação |4|
| Fazer Avaliação |5|
| Editar Conta |6|
| Deletar Conta |7|
| Editar Avaliação |8|
| Cancelar Tentativa |9|
| Deletar Matéria |10|
| Deletar Avaliação |11|

# Responsável por cada entidade
Pedro Henrique Jaoulack de Carvalho - Responsável pela entidade matéria.
Emmanuel Dickson Teye - Responsável pela entidade aluno. 
Davi Gabriel Leal louback - Responsável pela entidade avaliação 