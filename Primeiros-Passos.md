#Primeiros Passos
Para utilizar o Brino, baixe a versão mais recente na página de [releases](https://github.com/RatosDePC/Brino/releases). Depois de baixar, extraia os aquivos em algum lugar que você lembre (Dar cabeçadas no teclado e nomear suas coisas com "luifgblirbdligdbs", pode ser bem divertido, mas é bem inconveniente na hora de achar os seus arquivos depois de um tempo).
##Instalando e configurando o Notepad++
Antes de mais nada vamos descobrir pra que essa bagaça com nome simpático serve:    
Nada mais do que um bloco de notas que exagerou no whey para nos dar uma forcinha (O que eu estou fazendo da minha vida? = /, desculpas pelo trocadilho), nesse maromba que escreveremos os códigos.
Para escrever o código utilizando o Notepad++, instale-o a partir [deste](https://notepad-plus-plus.org/repository/6.x/6.8.8/npp.6.8.8.Installer.exe) link. Depois de instalado, siga os passos para configurar o Br++ (linguagem do brino) no Notepad++:
0. Ligue o seu computador (parece meio inútil ter que dizer isso, mas nunca duvide da capacidade humana, nem pra mais, nem pra menos);   
1. Abra o Notepad++;    
2. Selecione a aba `Linguagem` (na parte superior) e clique em `Defina sua linguagem...`;    
3. Na aba aberta, clique em `Importar` e procure o arquivo <BrppNotepad> na pasta do release extraído(caso o arquivo não apareça para ser selecionado, abra a pasta e renomeie o arquivo <BrppNotepad> para <BrppNotepad.xml> e ele deverá aparecer);    
4. Reinicie o Notepad++;    
5. Ao abrir o Notepad++ para programar em Brino, selecione a aba `Linguagem` e clique em `Br++`;
6. orgulhe-se de seu progresso;    
7. desinstale o baidu.
   
##Testando o Brino
Para testar:    
1. baixe os [exemplos](https://github.com/Peixe3d/Brino/files/72546/exemplos.zip) e extraia em alguma pasta que você ache depois(A área de trabalho está linda hoje, não?);    
2. Abra a pasta de exemplos Básicos e selecione o arquivo Piscar.brpp. O Windows te perguntará como deve abrir o arquivo, selecione o Notepad++;     
3. Leia o arquivo o quanto quiser (Mesmo tendo sido criado por ratos de pc é ate simpático);     
4. Execute o arquivo BrinoCompiler.jar(Esse não é tão simpático... Nossa equipe de Design não é tão eficiente quanto gostaríamos, mas já estamos privando eles do sono para resolver isso ^^);      
5. Clique em compilar e selecione o arquivo Piscar.brpp(o mesmo que você abriu no Notepad). O programa mostrará um diálogo avisando que compilou o arquivo satisfatoriamente (parabéns);    
6. Para o próximo passo é necessário que você tenha o Arduino IDE instalado. Caso necessário, baixe-o [aqui](https://www.arduino.cc/en/Main/Software) e instale-o;         
7. Navegue até onde estava o arquivo Piscar.brpp(Você perdeu?!?... Bom... Basta repetir os passos 1,4 e 5) e abra o arquivo Piscar.ino (Não, ele não estava ai. O compilador o criou ^-^);    
8. Conecte seu Arduino ao computador, utilize um cabo USB para isso;     
9. No IDE do Arduino, selecione a placa correspondente ao modelo Arduino conectado ao computador e a COM serial certa em `Ferramentas`;     
10. Clique em `Upload`;     
11. Observe maravilhado o led do seu Arduino piscar, ou não = 3;    
11,5. Se não funcionar repita o passo 10 e confira se executou corretamente os passos anteriores;    
11,75. Se os problemas persistirem, entrem em contato com um medico ou farmacêutico, leia a bula (brincadeira, enviei um e-mail para nossa equipe).