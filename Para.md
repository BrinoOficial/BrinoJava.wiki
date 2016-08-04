O **para** é um laço de repetição delimitado por chaves. Um contador de incremento é implementado para terminar o loop. O **para** é útil para qualquer operação repetitiva e é comumente utilizado com arrays para operar uma coleção de dados ou pinos.     
      
A inicialização do **para** possui três partes:    
      
```
para(inicializacao; condicao; incremento){            

   //instrucoes;       

}
```

A **inicialização** ocorre primeiro e apenas uma vez. A cada repetição a **condição** é testada; caso seja verdadeira, as instruções e o **incremento** são executados, então, a **condição** é testada novamente. Quando a condição se torna falsa, o loop acaba.     

## Exemplo     
```
//Variar o brilho de um LED usando um pino PWM    
Numero pinoPWM = 10; //LED em série com um resistor de 470 ohms no pino 10


Configuracao(){    
   // nao e necessaria configuracao     
}

Principal(){    
   para(Numero i = 0; i <= 255; i++){    
      Pino.escreverAnalogico(pinoPWM, i);    
   }
}
```

[Página Inicial da Documentação](https://github.com/StarFruitBrasil/Brino/wiki/Documenta%C3%A7%C3%A3o)
  
_Correções, sugestões e nova documentação devem ser postadas na página de [Issues](https://github.com/StarFruitBrasil/Brino/issues)_