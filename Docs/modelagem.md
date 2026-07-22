# Modelagem do Banco de Dados

## Entidades

### Academia

Representa a organização responsável pela gestão dos alunos, professores, planos e demais informações do sistema.

---

### Usuario

Representa uma pessoa que possui acesso ao sistema através de autenticação.

Exemplos:

- Administrador
- Professor
- Aluno

---

### Aluno

Representa uma pessoa matriculada em uma academia.

Possui informações cadastrais, plano contratado, pagamentos e treinos associados.

---

### Professor

Representa um profissional responsável pela criação e acompanhamento dos treinos dos alunos.

---

### Plano

Representa os planos oferecidos pela academia.

Exemplos:

- Mensal
- Trimestral
- Anual

---

### Pagamento

Representa os registros financeiros realizados pelos alunos.

Contém informações como valor, data de pagamento e situação da mensalidade.

---

### Treino

Representa um conjunto de exercícios criado para um aluno.

Pode conter informações como objetivo, data de criação e observações.

---

### Exercicio

Representa um exercício físico cadastrado no sistema.

Exemplos:

- Supino reto
- Agachamento
- Rosca direta

---

### TreinoExercicio

Representa a associação entre um treino e seus exercícios.

Contém informações específicas da execução do exercício dentro daquele treino.

Exemplos:

- Número de séries
- Quantidade de repetições
- Carga utilizada
- Tempo de descanso

---

# Relacionamentos

## Academia e Aluno

Uma academia pode possuir vários alunos.

Relacionamento:
