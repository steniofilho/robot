# Keywords úteis do Robot Framework

Conjunto de keywords interessantes para interação com sites web, chamdas de API para serem usadas em testes com Robot Framework

## Keywords para ações em sites web usando PLAYWRIGHT 

*URL:* [https://marketsquare.github.io/robotframework-browser/Browser.html]

> Library   Browser
<br />

- **Keyword para preencher campos de formulários do tipo `INPUT` e `TEXTAREA`**
```robot
Fill Text   seletor   texto
```
`seletor`: pode ser um *xpath* que irá identificar o componente na tela

`texto`: uma *string* com o valor que deseja inserir no campo

<br />

- **Keyword para interagir com `CHECKBOX` e `RADIO`**
```robot
Check Checkbox   seletor
```
`seletor`: pode ser um *xpath* que irá identificar o componente na tela

<br />

- **Keyword para *limpar* campos de formulários do tipo `INPUT` e `TEXTAREA`**
```robot
Clear Text   seletor
```
`seletor`: pode ser um *xpath* que irá identificar o componente na tela

<br />

- **Keyword acionar (clicar) botões ou qualquer componente clicável**
```robot
Click   seletor   button
```
`seletor`: pode ser um *xpath* que irá identificar o componente na tela

`button`: tem o valor padrão `left` que é o botão esquedo do mouse. Caso queira o botão direito, use `right`


<br />

- **Keyword desselecionar (desmarcar) todas oções do componente `SELECT` e demais componentes que possuem opções para selecionar**
```robot
Deselect Options   seletor
```
`seletor`: pode ser um *xpath* que irá identificar o componente na tela

<br />

- Keyword para ler o estado de um `CHECKBOX` se está marcado ou não
```robot
Get Checkbox State   seletor
```
`seletor`: pode ser um *xpath* que irá identificar o componente na tela

### ainda precisam ser estudados
```robot
Keyboard Key
Press Keys
Select Options By
Scroll To Element
Uncheck Checkbox
Wait For Elements State
```

