```vb
<Serializable()>
Public Structure OpSrvInformationScheme
    Dim Players As List(Of OpSrvUserInfo)
End Structure
```
***
* ##### Estrutura que armazena informações do servidor. _Essa função poderá sofrer alterações em sua declaração no futuro_.
***
Campos:

* **Players** - Uma lista de informações contidas em estruturas **_[OpSrvUserInfo](https://github.com/MurylloEx/OpBotAPI/wiki/Estrutura-OpSrvUserInfo)_**.