```vb
Public Structure OpClntUser
    Dim Username As String
    Dim Land As String
    Dim Rank As String
    Dim Alliance As String
End Structure
```
***
* ##### Estrutura referente ao usuário cliente. Pode ser obtida através do campo **_[User](hdf)_** da estrutura **_[OpClntInternalData](hfj)_**.
***
Os campos representam, respectivamente:

* **Username** - Nome do usuário cliente.
* **Land** - Id das terras do usuário cliente.
* **Rank** - Ranking de pontos do usuário cliente.
* **Alliance** - Nome da aliança do usuário cliente.