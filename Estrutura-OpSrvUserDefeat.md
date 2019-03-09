```vb
<Serializable()>
Public Structure OpSrvUserDefeat
    Dim InstantOfDefeats As Date
    Dim Count As UShort
End Structure
```
***
Estrutura que indica derrota sofrida pelo usuário.
***
Campos:
* **InstantOfDefeats** - Instante aproximado em que ocorreu(ocorreram) a(s) derrota(s). A margem de erro é tão pequena quanto maior for a taxa de atualização da função **_[OpSrvUpdateInfo](https://github.com/MurylloEx/OpBotAPI/wiki/Rotina-OpSrvUpdateInfo)_**;
* **Count** - Quantidade de derrotas sofridas próximo àquele instante **_InstantOfDefeats_**.
***
> Essa estrutura pode ser serializada, ou seja, armazenada em binário num arquivo. Veja **_[OpSrvUserInfo](https://github.com/MurylloEx/OpBotAPI/wiki/Estrutura-OpSrvUserInfo)_** no campo **_LastDefeats_**.