Depois de criar uma função configuração, a qual inicializa e define os valores iniciais, a função Principal() executa repetidamente suas instruções, permitindo que o seu programa possa reagir a cada resposta obtida. Use-a para controlar ativamente o Arduino.    
     
## **Exemplo**

``` 
Numero pinoBotao = 3;  
     
//a Configuracao inicializa a porta USB e o pino do botao    
Configuracao(){    
   USB.conectar(9600);    
   Pino.definirModo(pinoBotao, Entrada);    
}    
    
//Principal verifica o botao a cada vez     
//e manda para a porta USB se estiver pressionado    
Principal(){    
   se(Pino.ler(pinoBotao) == Ligado){     
      USB.enviar('L');     
   }senao{    
      USB.enviar('D');    
   }    
   esperar(1000);    
}  
```
[Página Inicial da Documentação](https://github.com/StarFruitBrasil/Brino/wiki/Documenta%C3%A7%C3%A3o)
  
_Correções, sugestões e nova documentação devem ser postadas na página de [Issues](https://github.com/StarFruitBrasil/Brino/issues)_