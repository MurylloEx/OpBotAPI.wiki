```vb
<Serializable()>
Public Structure OpSrvUserVictory
    Dim InstantOfVictories As Date
    Dim Count As UShort
End Structure
```
***
* ##### Estrutura que simboliza uma vitória em um combate.
***
Campos da estrutura:
* **InstantOfVictories** - Instante em que a(s) vitória(s) ocorreu(ocorreram). Há uma particularidade nesse campo: _o instante é medido com uma margem de erro dependente da taxa de atualização da função **[OpSrvUpdateInfo](https://github.com/MurylloEx/OpBotAPI/wiki/Rotina-OpSrvUpdateInfo)**_, podendo chegar à uma margem de erro de alguns segundos apenas ou até minutos;
* **Count** - A quantidade de vitórias conquistadas próximo ao instante **_InstantOfVictories_**.
***
> Essa estrutura pode ser serializada, ou seja, armazenada em binário num arquivo. Veja **_[OpSrvUserInfo](https://github.com/MurylloEx/OpBotAPI/wiki/Estrutura-OpSrvUserInfo)_** no campo **_LastVictories_**.