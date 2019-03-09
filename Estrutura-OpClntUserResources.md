
```vb
Public Structure OpClntUserResources
    Dim Oil As String
    Dim Cerosin As String
    Dim Diesel As String
    Dim Ammunition As String
    Dim Money As String
    Dim Gold As String
    Dim Diamonds As String
    Dim Points As String
End Structure
```
***

* ##### Estrutura que contém os valores brutos dos recursos da conta do usuário cliente. Pode ser obtido através da função _[OpClntResources](https://github.com/MurylloEx/OpBotAPI/wiki/Fun%C3%A7%C3%A3o-OpClntResources)_.

***

Os valores dos campos correspondem respectivamente à:
* **Oil** - Quantidade de petróleo na conta;
* **Cerosin** - Quantidade de querosene refinado na conta;
* **Diesel** - Quantidade de diesel refinado na conta;
* **Ammunition** - Quantidade de munição na conta;
* **Money** - Dinheiro disponível na conta;
* **Gold** - Quantidade de ouro disponível na conta;
* **Diamonds** - Quantidade de diamantes na conta;
* **Points** - Pontuação do jogador.

***

**OBS:** Os campos são do tipo **_String_** por representarem números, por vezes, exorbitantes.