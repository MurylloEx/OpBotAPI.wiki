```vb
Public Structure OpClntBuilding
    Dim State As String
    Dim Amount As String
    Dim Id As String
    Dim Title As String
End Structure
```
***
* ##### Estrutura referente à um tipo de construção. Essa estrutura pode ser obtida a partir da matriz no campo **_[Buildings](https://github.com/MurylloEx/OpBotAPI/wiki/Estrutura-OpClntBuilding)_** em **_[OpClntInternalData](https://github.com/MurylloEx/OpBotAPI/wiki/Estrutura-OpClntInternalData)_**.
***
Os campos da estrutura, representam, respectivamente:
* **State** - Estado da construção (construído ou não construído);
* **Ammount** - Quantidade de construções/nível de uma construção (para simuladores, quartel general...);
* **Id** - Id da construção;
* **Title** - Título da construção (exemplo: juros do banco).