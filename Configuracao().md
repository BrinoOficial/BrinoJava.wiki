# Configuracao
A função Configuracao() é utilizada quando seu rascunho começa. Usa-se para inicializar variáveis, modos de pino, etc. Será executada apenas uma vez, após cada reset da placa Arduíno.

## **Exemplo**

``` 
Numero pinoBotao = 3;  
 
Configuracao(){    
   USB.conectar(9600);    
   Pino.definirModo(pinoBotao, Entrada);    
}    
    
Principal(){    
   //...    
}  
```
[Página Inicial da Documentação](https://github.com/StarFruitBrasil/Brino/wiki/Documenta%C3%A7%C3%A3o)
  
_Correções, sugestões e nova documentação devem ser postadas na página de [Issues](https://github.com/StarFruitBrasil/Brino/issues)_