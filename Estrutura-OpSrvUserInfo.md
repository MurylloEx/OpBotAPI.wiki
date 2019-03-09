```vb
<Serializable()>
Public Structure OpSrvUserInfo
    Dim PlayerName As String
    Dim PlayerMail As String
    Dim PlayerCountry As String
    Dim PlayerGameCountry As String
    Dim PlayerCoords As String
    Dim PlayerWinBattles As String
    Dim PlayerLostBattles As String
    Dim PlayerAllyFullname As String
    Dim PlayerFactories As String
    Dim PlayerMines As String
    Dim PlayerRefineries As String
    Dim PlayerLoot As UShort
    Dim PlayerPoints As String
    Dim PlayerBattlePoints As String
    Dim PlayerOnline As Boolean
    Dim PlayerLocked As Boolean
    Dim PlayerHoliday As Boolean
    Dim PlayerBlocked As Boolean
    Dim PlayerPointsRanking As UShort
    Dim PlayerBattleRanking As Short
    Dim LastTimeOnline As Date
    Dim LastDefeats As List(Of OpSrvUserDefeat)
    Dim LastVictories As List(Of OpSrvUserVictory)
End Structure
```
***
