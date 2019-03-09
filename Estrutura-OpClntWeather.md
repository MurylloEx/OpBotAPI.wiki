```vb
Public Structure OpClntWeather
    Dim Id As String
    Dim Min As UShort
    Dim Max As UShort
    Dim Name As String
    Dim EndDate As DateTime
End Structure
```
***
* ##### Estrutura referente ao clima do país do usuário cliente. Essa estrutura pode ser obtida através do campo **_[Weather](https://github.com/MurylloEx/OpBotAPI/wiki/Estrutura-OpClntWeather)_** de **_[OpClntInternalData](https://github.com/MurylloEx/OpBotAPI/wiki/Estrutura-OpClntInternalData)_**.
***
Os valores dos campos equivalem, respectivamente à:
* **Id** - Id do clima.
* **Min** - Tempo mínimo em segundos para uma ação dependente do clima.
* **Max** - Tempo máximo em segundos para uma ação dependente do clima.
* **Name** - Nome do clima.
* **EndDate** - Data e horário exatos em que o clima mudará.