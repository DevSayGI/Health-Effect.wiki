*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir navegador na tela de tarefas
Suite Teardown    Fechar navegador

*** Variables ***
${URL}              http://localhost:3000/nova-tarefa
${BROWSER}          chrome
${INPUT_TITULO}     id=titulo
${INPUT_DESC}       id=descricao
${BTN_SALVAR}       id=btnSalvar
${MENSAGEM}         id=mensagem

*** Test Cases ***
CT01 - Criar tarefa com todos os campos
    Dado que preenche o título    Comprar mantimentos
    E preenche a descrição    Ir ao mercado
    Quando clicar em salvar
    Então deve exibir    Tarefa criada com sucesso

CT02 - Criar tarefa sem título
    Dado que preenche o título    ${EMPTY}
    E preenche a descrição    Ir ao mercado
    Quando clicar em salvar
    Então deve exibir    Título obrigatório

CT03 - Criar tarefa sem descrição
    Dado que preenche o título    Comprar mantimentos
    E preenche a descrição    ${EMPTY}
    Quando clicar em salvar
    Então deve exibir    Tarefa criada com sucesso

*** Keywords ***
Abrir navegador na tela de tarefas
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que preenche o título
    [Arguments]    ${titulo}
    Input Text    ${INPUT_TITULO}    ${titulo}

E preenche a descrição
    [Arguments]    ${desc}
    Input Text    ${INPUT_DESC}    ${desc}

Quando clicar em salvar
    Click Button    ${BTN_SALVAR}

Então deve exibir
    [Arguments]    ${msg}
    Element Text Should Be    ${MENSAGEM}    ${msg}

Fechar navegador
    Close Browser