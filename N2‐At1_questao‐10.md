*** Settings  ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de login
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}              http://localhost:3000/login
${BROWSER}          chrome

${INPUT_EMAIL}      id=email
${INPUT_SENHA}      id=senha
${BOTAO_ENTRAR}     id=btnEntrar
${MENSAGEM}         id=mensagem

*** Test Cases ***
CT01 - Deve realizar login com dados válidos
    Dado que o usuário informa o email    usuario@email.com
    E informa a senha    12345678
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Login realizado com sucesso

CT02 - Deve validar email obrigatório
    Dado que o usuário informa o email    ${EMPTY}
    E informa a senha    12345678
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Email obrigatório

CT03 - Deve validar email inválido
    Dado que o usuário informa o email    usuarioemail.com
    E informa a senha    12345678
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Email inválido

CT04 - Deve validar senha obrigatória
    Dado que o usuário informa o email    usuario@email.com
    E informa a senha    ${EMPTY}
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Senha obrigatória

*** Keywords ***
Dado que o usuário acessa a tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o email
    [Arguments]    ${email}=${EMPTY}
    Clear Element Text    ${INPUT_EMAIL}
    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}=${EMPTY}
    Clear Element Text    ${INPUT_SENHA}
    Input Password    ${INPUT_SENHA}    ${senha}

Quando solicitar o login
    Click Button    ${BOTAO_ENTRAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser