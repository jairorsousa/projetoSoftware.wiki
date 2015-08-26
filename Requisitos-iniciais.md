#Lista de requisitos
###[RF001] - Cadastro da Instituição

Permite o cadastro da instituição que o software gerenciará eventos.

Atributos necessários:

CÓDIGO - obrigatório.

NOME FANTASIA - obrigatório.

CNPJ - obrigatório.

ENDEREÇO - não obrigatório.

###[RF002] - Cadastro de tipos de locais

Permite o cadastro dos tipos de locais que a instituição usará para o evento. Ex: Sala, Auditório, Laboratório.

Atributos necessários:

CÓDIGO - Obrigatório.

NOME - Obrigatório.

###[RF003] - Cadastro de locais

Permite o cadastro dos locais que a instituição usará para o evento. Ex: Sala 102 do bloco 02 - 50 vagas, Laboratório A no Bloco 03 25 vagas

Atributos necessários

CÓDIGO - Obrigatório

NOME - Obrigatório

TIPO DE LOCAL - Obrigatório

BLOCO

CAPACIDADE - Obrigatório e maior que zero.

###[RF004] - Cadastro de turno

Permite cadastrar turnos de funcionamento de um curso.

Atributos necessários

CÓDIGO - Obrigatório

NOME - Obrigatório

###[RF005] - Cadastro de cursos

Permite o cadastro dos cursos da instituição.

Atributos necessários

CÓDIGO - Obrigatório

NOME - Obrigatório

TURNO - Obrigatório

###[RF006] - Cadastro de eventos acadêmicos

Permite o cadastro dos eventos acadêmicos que o sistema irá gerenciar.

Atributos necessários

CÓDIGO - Obrigatório

NOME - Obrigatório

INSTITUIÇÃO - Obrigatório

DATA INICIAL - Obrigatório

DATA FINAL - Obrigatório

DATA INICIAL INSCRIÇÃO - Obrigatório

DATA FINAL INSCRIÇÃO - Obrigatório

CARGA HORARIA - Obrigatório

[Jorge] - O sistema deverá relacionar o evento ao curso responsável. [Nonilton] - Este requisito foi removido por conflito de normalização do banco de dados

###[RF007] - Cadastro de sessões

Permite o cadastro das sessões de tempo do evento. Ex.: 1 Horário, 2 Horário ou todos os horários.

Atributos necessários

CÓDIGO - Obrigatório

NOME - Obrigatório

HORA INICIO - Obrigatório

HORA FINAL - Obrigatório

###[RF008] - Cadastro de tipos de atividades

Permite o cadastro dos tipos de atividades que o evento terá. Ex: Palestra, workshop, mesa redonda, Defesa de artigos...

Atributos necessários

CÓDIGO - Obrigatório

NOME - Obrigatório

###[RF009] - Cadastro de palestrantes

Permite o cadastro das pessoas que irão ministrar as atividades do evento. (Importante para emissão do certificado - informar o cpf).

Atributos necessários

CÓDIGO - Obrigatório

NOME - Obrigatório

EMAIL

Curriculum - (link para a plataforma lattes)

MINICURRILUM

TELEFONE

CPF - Obrigatório

###[RF010] - Cadastro de Organizadores

Permite o cadastro das pessoas envolvidas na organização para emissão de certificados.

Atributos necessários

CÓDIGO - Obrigatório

NOME - Obrigatório

EMAIL -

CPF - Obrigatório

[RF011] - Cadastro de atividades

Permite o cadastro das atividades que compõem o evento. Ex: Palestra: Recuperação de Informação (Emmanuel Xavier) 19/03/2015 - 19:20 - 20:00

Atributos necessários

CÓDIGO - Obrigatório

DESCRICAO - Obrigatório

TIPO DE ATIVIDADE - Obrigatório

PALESTRANTE - Obrigatório

CURSO - Obrigatório

EVENTO - Obrigatório

LOCAL - Obrigatório

SESSÃO DE TEMPO - Obrigatório

CARGA HORARIA - Obrigatório

###[RF012] - Controle de inscrições de ouvintes

Permite que o ouvinte efetue o seu cadastro no evento e monte a sua grade de atividades.

RF012.1 - O sistema deverá tratar choque de horários.

RF012.2 - O ouvinte deverá inserir pelo menos uma atividade na lista.

RF012.3 - O sistema deverá encaminhar a inscrição do ouvinte para o seu email.

Atributos necessários

CÓDIGO - Obrigatório

NOME - Obrigatório

CPF - Obrigatório

EVENTO - Obrigatório

EMAIL - Obrigatório

LISTA DE ATIVIDADES - Obrigatório

[Jorge] - Seria interessante ter um requisito relativo à emissão de boleto para pagamento de inscrição. (Mesmo que o pagto. seja em espécie na hora do evento) [Nonilton] - Requisitos futuros (se um dia necessário).

###[RF013] - Emissão de cartão de acesso

Emite o cartão da inscrição do ouvinte listando as atividades que o mesmo está inscrito.

Informações impressas no cartão:

CÓDIGO DA INSCRICAO

NOME DO INSCRITO

NOME DO EVENTO

NOME DA INSTITUIÇÃO

LISTA DE ATIVIDADES

LOCAL DA ATIVIDADE

EX.: NOME DO ATIVIDADE - DATA DO EVENTO - HORA INICIO E TERMINO DO EVENTO.

[RF014] - Emissão da lista de inscritos por atividade

Emite a lista de inscritos por atividades para identificação nas portas das salas.

Dados da impressão

NOME DA INSTITUIÇÃO

NOME DO EVENTO

NOME DA ATIVIDADE

DATA E HORA DA ATIVIDADE

LOCAL DA ATIVIDADE

LISTA DOS INSCRITOS (NOMES)

###[RF015] - Emissão da lista de inscritos nas atividades

Ex: Palestra de R.I - 40 Inscritos. Dados da impressão

NOME DA INSTITUIÇÃO

NOME DO EVENTO

NOME DA ATIVIDADE

DATA E HORA DA ATIVIDADE

LOCAL DA ATIVIDADE

QUANTIDADE DE INSCRITOS

[RF016] - Emissão de certificados para participantes (PALESTRANTE)

Emite os certificados dos palestrantes através do CPF.

Dados da impressão

NOME DA INSTITUIÇÃO

NOME DO EVENTO

NOME DA ATIVIDADE

CARGA HORARIA DA ATIVIDADE

NOME DO PALESTRANTE

###[RF017] - Emissão de certificados para ouvintes

Emite os certificados dos ouvintes através do CPF.

Dados da impressão

NOME DA INSTITUIÇÃO

NOME DO EVENTO

NOME DA ATIVIDADE

CARGA HORARIA DA ATIVIDADE

NOME DO INSCRITO

[RF018] - Recepção de Trabalhos

Recebe os trabalhos e os classifica por curso/atividade de inscrição, emitindo comprovante de entrega com os dados do trabalho. (REQUISITOS FUTURO)

###[RF019] - Emissão de certificados para organizadores

Emite os certificados dos ouvintes através do CPF.

Dados da impressão

NOME DA INSTITUIÇÃO

NOME DO EVENTO

NOME DA ATIVIDADE

CARGA HORARIA DA ATIVIDADE

NOME DO ORGANIZADOR