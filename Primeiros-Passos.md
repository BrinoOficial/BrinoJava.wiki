#Primeiros Passos
Para utilizar o Brino, baixe a versão mais recente da página de [releases](https://github.com/RatosDePC/Brino/releases). Depois de baixar, extraia os aquivos em algum lugar que você lembre(Aquela área de trabalho bagunçada onde você coloca tudo deve servir...).
##Configurando o Notepad++
Para escrever o código utilizando o Notepad++, instale-o a partir [deste](https://notepad-plus-plus.org/repository/6.x/6.8.8/npp.6.8.8.Installer.exe) link. Depois de instalado, siga os passos para configurar o Br++ (linguagem do brino) no Notepad++:    
1. Abra o Notepad++;    
2. Selecione a aba `Linguagem` e clique em `Define sua linguagem...`;    
3. Na aba aberta, clique em `Importar` e procure o arquivo <BrppNotepad> na pasta do release extraído(caso o arquivo não apareça para ser selecionado, abra a pasta e renomeie o arquivo <BrppNotepad> para <BrppNotepad.xml> e ele deverá aparecer);    
4. Reinicie o Notepad++;    
5. Ao abrir o Notepad++ para programar em Brino, selecione a aba `Linguagem` e clique em `Br++`;   
##Testando o Brino
Para testar:    
1. baixe os [exemplos](https://github.com/Peixe3d/Brino/files/72546/exemplos.zip) e extraia em alguma pasta que você ache depois(Já sabe... a Área de Trabalho está linda hoje...);    
2. Abra a pasta de exemplos Básicos e selecione o arquivo Piscar.brpp. O Windows te perguntará como deve abrir o arquivo, selecione o Notepad++;     
3. Leia o arquivo o quanto quiser(é até bonitinho!);     
4. Execute o arquivo BrinoCompiler.jar(Esse não é tão bonito... Nossa equipe de Design só é composta por homens, estamos dando o nosso melhor pra deixar um pouco mais bonito...);      
5. Clique em compilar e selecione o arquivo Piscar.brpp(o mesmo que você abriu no Notepad). O programa mostrará um diálogo avisando que compilou o arquivo satisfatoriamente;    
6. Para o próximo passo é necessário que você tenha o Arduino IDE instalado. Caso necessário, baixe-o [aqui](https://www.arduino.cc/en/Main/Software) e instale-o;         
7. Navegue até onde estava o arquivo Piscar.brpp(Você perdeu?!?... Bom... Basta repetir os passos 1,4 e 5) e abra o arquivo Piscar.ino(Não, ele não estava ai. O compilador o criou);    
8. Conecte seu Arduino ao computador;     
9. No IDE do Arduino, selecione a placa e a COM serial certa em `Ferramentas`;     
10. Clique em `Upload`;     
11. Observe maravilhado o led do seu Arduino piscar;    