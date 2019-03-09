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
* **InstantOfVictories** - Instante em que a(s) derrota(s) ocorreu(ocorreram). Há uma particularidade nesse campo: _o instante é medido com uma margem de erro de dependente da taxa de atualização da função **_[OpSrvUpdateInfo](dfh)_**_, podendo chegar em uma margem de erro de alguns segundos apenas, até minutos;
* **Count** - A quantidade de vitórias conquistadas próximo ao instante **_InstantOfVictories_**.
***
> Essa estrutura pode ser serializada, ou seja, armazenada em binário num arquivo. Veja **_[OpSrvUserInfo](dfh)_** no campo **_LastVictories_**.