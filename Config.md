
## [Jump down to detailed document](asdd)
```
version: v1.0
enablePlugin: true
prefix: '&a&lBANKING » '
enableSound: true
uiSound: UI_BUTTON_CLICK
actionSound: ENTITY_PLAYER_LEVELUP
openSound: open
completeSound: complete
firstJoinMoneySound: ENTITY_PLAYER_LEVELUP
minimumActionFee: 10.0
closeGuiAfterAction: true
showInfoAboutPlugin: true
firstJoinMoney: 2500.0
enableOverdraft: false
fillInventories: true
fillMaterial: RED_STAINED_GLASS_PANE
creationWandName: '&a&lCreation Wand'
creationWandMaterial: Iron_Hoe
creationWandID: 120
destructionWandName: '&c&lDestruction Wand'
destructionWandMaterial: Stick
destructionWandID: 0
defaultInventoryType: bank
defaultMachineMaterial: Iron_Hoe
defaultMachineCustomID: 120
defaultMachineHologramEnabled: true
defaultMachineHologramText: '&a&lATM'
defaultMachineChargeUse: 0
defaultChargeUseHologramText: '&c&lFee: &a&l${price}'
bankMenu: '&a&lBANK'
adminMenu: '&c&lBANK MANAGEMENT'
notAvailable: '&c&lSorry!&c This option aren''t available currently.'
isOffline: '&c&lSorry!&c This aren''t online currently.'
noPermission: '&cYou do not have permission to do that.'
reloadMessage: '&aConfiguration files have been reloaded successfully!'
saveMessage: '&6Configuration files have been saved successfully!'
machineCreated: '&aYou created a new machine successfully!'
machineRemoved: '&6You removed the machine successfully!'
gaveWandMessage: '&2You received {wand} &2successfully!'
noSuchAccount: '&c&lNo such account, try again:'
noLastAccount: '&7&lNo account modified,'
editModeMessage: '&fYou editing &f&l{player} &fbank account.'
editModeActionMessage: '&7Action selected: &8&l{action}'
writeDownMessage: '&7&lPlease write down player''s nickname:'
writeDownAmount: '&7&lPlease write down numeric value only:'
giveMoneyMessage: '&aYou gave &f&l{player} &2&l${money} &asuccessfully!'
takeMoneyMessage: '&fcYou took from &f&l{player} &2&l${money} &csuccessfully!'
resetMoneyMessage: '&6You reset &f&l{player} &6balance successfully!'
setMoneyMessage: '&6You set &f&l{player} &6balance to &2&l${money} &6successfully!'
frozeAccountMessage: '&3You &6&lfroze &f&l{player} &3bank account successfully!'
unfrozeAccountMessage: '&3You &a&lunfroze &f&l{player} &3bank account successfully!'
noMoneyMessage: '&c&lSorry! &cYou don''t have enough money in order to complete this
  action.'
chargeUseMessage: '&c&lSorry! &cYou need to hold &a&l${price} &cin order to use this
  machine.'
minimumActionFeeMessage: '&c&lSorry! &cMinimum action fee is &6&l${price}&c!'
withdrawallMessage: '&6&l-${money}'
withdrawMessage: '&6&l-${money}'
depositMessage: '&a&l+${money}'
depositallMessage: '&a&l+${money}'
balanceMessage: '&2&l${money}'
firstJoinMoneyMessage: '&aYou received &a&l{money} &abecause you joined for the &a&lfirst
  time!'
buttonFormat: '{amount}'
```

| Value | Description |
| ------------- | ------------- |
| `version` | `Current version of the plugin (do not modify it)` |
| `enablePlugin` | Toggle to enable/disable plugin |
| `enablePlugin` | Toggle to enable/disable plugin |
| `enablePlugin` | Toggle to enable/disable plugin |
| `enablePlugin` | Toggle to enable/disable plugin |


prefix: '&a&lBANKING » '
enableSound: true
uiSound: UI_BUTTON_CLICK
actionSound: ENTITY_PLAYER_LEVELUP
openSound: open
completeSound: complete
firstJoinMoneySound: ENTITY_PLAYER_LEVELUP
minimumActionFee: 10.0
closeGuiAfterAction: true
showInfoAboutPlugin: true
firstJoinMoney: 2500.0
enableOverdraft: false
fillInventories: true
fillMaterial: RED_STAINED_GLASS_PANE
creationWandName: '&a&lCreation Wand'
creationWandMaterial: Iron_Hoe
creationWandID: 120
destructionWandName: '&c&lDestruction Wand'
destructionWandMaterial: Stick
destructionWandID: 0
defaultInventoryType: bank
defaultMachineMaterial: Iron_Hoe
defaultMachineCustomID: 120
defaultMachineHologramEnabled: true
defaultMachineHologramText: '&a&lATM'
defaultMachineChargeUse: 0
defaultChargeUseHologramText: '&c&lFee: &a&l${price}'
bankMenu: '&a&lBANK'
adminMenu: '&c&lBANK MANAGEMENT'
notAvailable: '&c&lSorry!&c This option aren''t available currently.'
isOffline: '&c&lSorry!&c This aren''t online currently.'
noPermission: '&cYou do not have permission to do that.'
reloadMessage: '&aConfiguration files have been reloaded successfully!'
saveMessage: '&6Configuration files have been saved successfully!'
machineCreated: '&aYou created a new machine successfully!'
machineRemoved: '&6You removed the machine successfully!'
gaveWandMessage: '&2You received {wand} &2successfully!'
noSuchAccount: '&c&lNo such account, try again:'
noLastAccount: '&7&lNo account modified,'
editModeMessage: '&fYou editing &f&l{player} &fbank account.'
editModeActionMessage: '&7Action selected: &8&l{action}'
writeDownMessage: '&7&lPlease write down player''s nickname:'
writeDownAmount: '&7&lPlease write down numeric value only:'
giveMoneyMessage: '&aYou gave &f&l{player} &2&l${money} &asuccessfully!'
takeMoneyMessage: '&fcYou took from &f&l{player} &2&l${money} &csuccessfully!'
resetMoneyMessage: '&6You reset &f&l{player} &6balance successfully!'
setMoneyMessage: '&6You set &f&l{player} &6balance to &2&l${money} &6successfully!'
frozeAccountMessage: '&3You &6&lfroze &f&l{player} &3bank account successfully!'
unfrozeAccountMessage: '&3You &a&lunfroze &f&l{player} &3bank account successfully!'
noMoneyMessage: '&c&lSorry! &cYou don''t have enough money in order to complete this
  action.'
chargeUseMessage: '&c&lSorry! &cYou need to hold &a&l${price} &cin order to use this
  machine.'
minimumActionFeeMessage: '&c&lSorry! &cMinimum action fee is &6&l${price}&c!'
withdrawallMessage: '&6&l-${money}'
withdrawMessage: '&6&l-${money}'
depositMessage: '&a&l+${money}'
depositallMessage: '&a&l+${money}'
balanceMessage: '&2&l${money}'
firstJoinMoneyMessage: '&aYou received &a&l{money} &abecause you joined for the &a&lfirst
  time!'
buttonFormat: '{amount}'
