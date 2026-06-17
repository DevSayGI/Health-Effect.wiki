*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa o carrinho de compras
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                   http://localhost:3000/carrinho
${BROWSER}               chrome

${INPUT_QUANTIDADE}      id=quantidade
${BOTAO_ATUALIZAR}       id=btnAtualizar
${MENSAGEM}              id=mensagem

*** Test Cases ***
CT01 - Deve atualizar quantidade com valor válido
    Dado que o usuário informa a quantidade    3
    Quando solicitar a atualização
    Então o sistema deve apresentar a mensagem    Quantidade atualizada com sucesso

CT02 - Deve validar quantidade zero
    Dado que o usuário informa a quantidade    0
    Quando solicitar a atualização
    Então o sistema deve apresentar a mensagem    Quantidade deve ser maior que zero

CT03 - Deve validar quantidade negativa
    Dado que o usuário informa a quantidade    -1
    Quando solicitar a atualização
    Então o sistema deve apresentar a mensagem    Quantidade deve ser maior que zero

CT04 - Deve validar quantidade com texto
    Dado que o usuário informa a quantidade    abc
    Quando solicitar a atualização
    Então o sistema deve apresentar a mensagem    Quantidade inválida

*** Keywords ***
Dado que o usuário acessa o carrinho de compras
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa a quantidade
    [Arguments]    ${quantidade}=${EMPTY}
    Clear Element Text    ${INPUT_QUANTIDADE}
    Input Text    ${INPUT_QUANTIDADE}    ${quantidade}

Quando solicitar a atualização
    Click Button    ${BOTAO_ATUALIZAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser.

