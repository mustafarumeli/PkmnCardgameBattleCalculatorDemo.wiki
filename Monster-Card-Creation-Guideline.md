> When creating monster cards located in "https://docs.google.com/spreadsheets/d/1lz5QRy9cJ0o8eLabsBeC0a3Rzu_P_ykZbsWt139H6FE" following guidelines should met

> ALL Monster Cards **must** be created in PkmnCardgameBattleCalculatorDemo/PkmnCardgameBattleCalculatorDemo/BattleCalculatorDemo.Cards/MonsterCards/ folder 

 1. Monster Cards **must** inherit BattleCalculatorDemo.Cards.MonsterCards.MonsterCard ckass
 2. Hp, Atk, and Def parameteres **must** set 
 3. Every Monster Card **must** have at least one BattleCalculatorDemo.AbstractionLayer.IMonsterType 
 4. If Monster Card can evolve it **must** implement BattleCalculatorDemo.Cards.ItemCards.Evolve.IEvolve interface
 5. If Monster Card can devolve it **must** implement BattleCalculatorDemo.Cards.ItemCards.Evolve.IDevolve interface

> Each attribute(s) that Monster Card has must be added **Attributes** List of Monster Card class
> Monster Cards attribute(s) that trigger inside of combat does not need further instractions

> Following instrucations are for Monster Cards with attribute(s) that trigger outside of combat
 1. If Monster Card has an attribute that does something when Card is Drawn it **must** implement BattleCalculatorDemo.CQ.Notifications.CardDrawnNotification
 2. If Monster Card has an attribute that does something when Card is Played it **must** implement BattleCalculatorDemo.CQ.Notifications.CardPlayedNotification
 3. If Monster Card has an attribute that does something when Card Attacked that turn it **must** implement BattleCalculatorDemo.CQ.Notifications.CardAttackedNotification
 4. If Monster Card has an attribute that does something when Card Defended that turn it **must** implement BattleCalculatorDemo.CQ.Notifications.CardDefendedNotification
 5. If Monster Card has an attribute that does something before Card is Evolved it **must** implement BattleCalculatorDemo.CQ.Notifications.CardEvolvedNotification
 6. If Monster Card has an attribute that does something before Card is Devolved it **must** implement BattleCalculatorDemo.CQ.Notifications.CardPlayedNotification
 7. If Monster Card has an attribute that does something when Card is Destroyed it **must** implement BattleCalculatorDemo.CQ.Notifications.CardDiedNotification
 8. IF Monster Card has an attribute that does something when Turn starts it **must** implement BattleCalculatorDemo.CQ.Notifications.TurnStartedNotification
 9. IF Monster Card has an attribute that does something when Turn ends it **must** implement BattleCalculatorDemo.CQ.Notifications.TurnPassedNotification



