# Especificação do Caso de Uso: Controle de Usuários

**Identificador**:
UC-01 (ref. F 1.1)

**Nome**:
Inserir usuário

**Ator Principal**:
Usuário

**Objetivo**:
Cadastrar um novo estudante no sistema

**Pré-condições**:
Sistema em execução com conexão ao banco via JDBC; e-mail
informado ainda não cadastrado

**Fluxo principal**:
1. Usuário seleciona "Inserir usuário"
2. Sistema solicita nome e e-mail
3. Usuário informa os dados
4. Sistema valida formato do e-mail e unicidade do cadastro
5. Objeto Usuario é persistido via UsuarioDAO
6. Sistema confirma o cadastro

**Fluxos alternativos**:

4. a. E-mail em formato inválido → sistema exibe erro e retorna ao passo 2 
4. b. E-mail já cadastrado → sistema exibe aviso de duplicidade e retorna ao passo 2

**Pós-condições**:
Usuário registrado no banco de dados e apto a ter carteiras vinculadas








