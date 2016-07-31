O **se/senao** permite maior controle sobre o fluxo de código do que o **se** utilizado sozinho. Permite que múltiplos testes sejam agrupados. Por exemplo, uma entrada analógica pode ser testada e uma ação tomada se a entrada for inferior a 500, e outra, se a entrada for de 500 ou maior. O código ficaria assim:
```
se (entradaDoPino < 500){    
   //acao A     
}senao{     
   //acao B     
}
```
O **senao** pode proceder outro **se**, para que vários testes mutualmente exclusivos sejam executados concomitantemente.    

Os testes serão efetuados até que algum retorne Verdadeiro. Quando ele for encontrado, seu bloco de código será executado e o programa pulará para a linha depois da construção se/senao. Se nenhum teste retornar Verdadeiro, o bloco **senao** padrão será executado, caso exista um.    

Note que um bloco **senao se** pode ser usado com ou sem um bloco **senao** padrão. A sequência de **se/senao**'s pode ser de qualquer tamanho.     

```
se (entradaDoPino < 500){    
   //acao A     
}senao se(entradaDoPino >= 1000){     
   //acao B     
}senao{    
   //acao C    
}
```