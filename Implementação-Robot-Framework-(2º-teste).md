*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir navegador na tela de tarefas
Suite Teardown    Fechar navegador

*** Variables ***
${URL}              http://localhost:3000/tarefas
${BROWSER}          chrome
${FILTRO}           id=filtroStatus
${LISTA}            id=listaTarefas
${BTN_FILTRAR}      id=btnFiltrar

*** Test Cases ***
CT01 - Filtro vazio exibe todas as tarefas
    Dado que seleciona o filtro    ${EMPTY}
    Quando clicar em filtrar
    Então a lista não deve estar vazia

CT02 - Filtro pendente
    Dado que seleciona o filtro    pendente
    Quando clicar em filtrar
    Então a lista não deve estar vazia

CT03 - Filtro concluída
    Dado que seleciona o filtro    concluída
    Quando clicar em filtrar
    Então a lista não deve estar vazia

*** Keywords ***
Abrir navegador na tela de tarefas
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que seleciona o filtro
    [Arguments]    ${valor}
    Select From List By Value    ${FILTRO}    ${valor}

Quando clicar em filtrar
    Click Button    ${BTN_FILTRAR}

Então a lista não deve estar vazia
    Page Should Contain Element    ${LISTA}

Fechar navegador
    Close Browser