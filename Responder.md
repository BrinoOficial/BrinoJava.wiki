A função **responder** termina uma função e retorna o valor de uma função antes utilizada, se desejar.

## Sintaxe 
responder;

responder valor; // ambas as formas sao validas

## Parâmetros 
valor: qualquer tipo de variavel ou constante.

## Exemplos 
Uma função para comparar uma entrada do sensor com um limiar.

```
 Numero checarSensor(){       
    Se (LerAnalogico(0) > 400) {
        responder 1;
    Senao{
        responder 0;
    }
}
```

A palavra-chave de retorno é útil para testar uma seção de código sem ter que " comentar " grandes seções de código , possivelmente um bug.

```
Principal(){

// ideia brilhante de codigo para testar ou responder

responder;

// o resto disfuncional de codigo aqui
// esse codigo nunca sera executado
}
```

[Página Inicial da Documentação](https://github.com/StarFruitBrasil/Brino/wiki/Documenta%C3%A7%C3%A3o)
  
_Correções, sugestões e nova documentação devem ser postadas na página de [Issues](https://github.com/StarFruitBrasil/Brino/issues)_