```vb
Public Structure OpClntInternalData
    Dim Version As String
    Dim PaymentHash As String
    Dim Weather As OpClntWeather
    Dim User As OpClntUser
    Dim Buildings As OpClntBuilding()
    Dim Tasks As OpClntTask()
    Dim Attacks As UShort
End Structure
```