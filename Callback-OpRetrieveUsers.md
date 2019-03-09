```vb
Public Delegate Function OpRetrieveUsers(ByVal playerName As String,
                                         ByVal playerAttackable As Boolean,
                                         ByVal playerOnline As Boolean,
                                         ByVal playerHoliday As Boolean,
                                         ByVal playerLocked As Boolean,
                                         ByVal playerProfileAddr As String,
                                         ByVal playerAllyName As String,
                                         ByVal playerAllyAddr As String,
                                         ByVal playerPoints As String,
                                         ByVal pointsRanking As UShort,
                                         ByVal battleRanking As Short) As Boolean
```
***
