# Índice

- [Lista inicial de requisitos](#lista-inicial-de-requisitos)
  - [Descrição dos atributos dos requisitos](#descrição-dos-atributos-dos-requisitos)
- [Diagramas de caso de uso](#diagramas-de-caso-de-uso)
- [Refinamento da lista inicial de requisitos com priorização](#refinamento-da-lista-inicial-de-requisitos-com-priorização)

## Lista inicial de requisitos

### Requisitos Funcionais
Nº | Descrição | Classificação | Dependências | Esforço | Relevância | Risco
--|--|--|--|--|--|--
00 | Instituição pode **cadastrar cursos disponíveis** na instituição e poder fazer isso automaticamente a partir de uma lista já existente. Na hora da criação deve ser possível também selecionar algumas informações que serão adicionadas (não necessariamente precisa inserir as mesmas informações para todas as instituições) | RF | - | Médio | Média | Baixo
01 | Instituição pode **cadastrar disciplinas dos cursos** automaticamente a partir de uma lista já existente | RF | - | Médio | Média | Baixo
02 | Instituição **cadastrar professores no sistema** a partir de uma lista já existentes, para inserir os professores em lote e automaticamente notificá-los após o cadastro com as credenciais de acesso | RF | - | Médio | Média | Baixo
03 | Instituição pode **cadastrar alunos no sistema** a partir de dados já existentes (no excel, por exemplo) com código do aluno e informações que a escola pode selecionar a partir de suas necessidades | RF | 01 | Médio | Média | Baixo
04 | Professor **fazer upload de materiais de estudo** e aluno poderá baixar esses materiais | RF | 01, 02 | Alta | Médio | Médio
05 | Poder **abrir salas de aulas ao vivo** para alunos e professor, com chat entre eles. O professor pode remover e mutar alunos e compartilhar a tela. Tanto o professor quanto os alunos podem ter a opção de abrir o áudio e a câmera de vídeo | RF | 02, 03 | Alto | Alta | Médio
06 | Professor pode **disponibilizar atividade para os alunos entregarem**. A atividade deve ter um prazo limite. | RF | 00, 01, 02, 03 | Médio | Alta | Alto
07 | Aluno pode **fazer upload das atividades** abertas pelo professor | RF | 00, 01, 02, 03, 08 | Médio | Alta | Alto
08 | Professor pode **fazer download de todos os arquivos** que enviou para sua própria disciplina | RF | 00, 01, 02, 03, 04, 08 | Baixo | Médio | Baixo
09 | Aluno pode **fazer download de todos os materiais** disponibilizados em todas as disciplinas do curso e todos os arquivos de atividade enviados | RF | 00, 01, 02, 03, 04, 08 | Baixo | Médio | Baixo
10 | Sistema deve **mostrar quais aulas estão acontecendo no momento que o aluno entrou** (caso haja), para facilitar o aluno a acessar o conteúdo | RF | 00, 01, 02, 03 | Baixo | Média | Baixo


### Requisitos Não Funcionais
Nº | Descrição | Classificação | Dependências | Esforço | Relevância | Risco
--|--|--|--|--|--|--
00 | **Limpar os arquivos enviados por alunos e professores da base de dados** após o semestre letivo para não consumir muitos recursos do servidor | RNF | - | Baixo | Média | Baixo
01 | Sistema deve ter **alta disponibilidade**, principalmente nos horários com mais acesso (horário de aula, semana de prova etc) | RNF | - | Médio | Alto | Alto
02 | A plataforma deve ser bonita visualmente e bem elaborada em termos de experiência do usuário, para o uso ser fácil e, principalmente, rápido | RNF | - | Baixo | Alto | Médio

## Descrição dos atributos dos requisitos

### Classificação dos requisitos
- **RF** = Requisito Funcional
- **RNF** = Requisito Não Funcional

### Dependências
**Número** de outros requisitos, os quais o requisito é dependente

### Esforço
Esforço para **desenvolver**. Pode ser:
- Alto
- Médio
- Baixo

### Relevância
Relevância para o **negócio**. Pode ser:
- Alta
- Média
- Baixa

### Risco
Risco para o projeto. Pode ser:
- Alto
- Médio
- Baixo


## Diagramas de caso de uso

Os atores envolvidos no projeto são:
- Instituição
- Professor
- Aluno

![Diagrama de casos de uso](https://github.com/ClaudioSiqueira/EducaON/blob/main/assets/use-cases.jpeg)

## Refinamento da lista inicial de requisitos com priorização

- 00 - Instituição cadastrar cursos da instituição
- 01 - Instituição cadastrar disciplinas
- 02 - Instituição cadastrar professores
- 03 - Instituição cadastrar  alunos
- 04 - Professor pode fazer uploads de materiais
- 05 - Professor pode abrir aulas ao vivo com os alunos
- 06 - Professor pode abrir atividades para os alunos entregarem
- 07 - Aluno pode fazer upload das atividades

Os demais requisitos continuam sendo importantes para o software, mas os principais para poder criar um software funcional são esses listados.

