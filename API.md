## Hook up with Banking
Simply add Banking.jar to your project build path as External Jar and set up on main class:
```
private BankingAPI bankingAPI;

public BankingAPI getBankingAPI() {
	return this.bankingAPI;
   }
```
and then you can access it from anywhere like: `YourPlugin.getInstance().getBankingAPI()`

### Available methods:
```
public Boolean depositMoney(Player player, double money, boolean message) {
    	return playerEvents.depositMoney(player, money, message);
    }
    
    public Boolean withdrawMoney(Player player, double money, boolean message) {
    	return playerEvents.withdrawMoney(player, money, message);
    }
    
    public Boolean giveMoney(Player player, double money, boolean message) {
    	return playerEvents.giveMoney(player, money, message);
    }
    
    public Boolean takeMoney(Player player, double money, boolean message) {
    	return playerEvents.takeMoney(player, money, message);
    }
    
    public void sendResourcepack(Player player) {
    	playerEvents.sendResourcepack(player);
    }
    
    public Boolean setMoney(Player player, double money, boolean message) {
    	return playerEvents.setMoney(player, money, message);
    }
    
    public Boolean resetMoney(Player player, boolean message) {
    	return playerEvents.resetMoney(player, message);
    }
    
    public Boolean clearSelection(Player player) {
    	return playerEvents.clearSelection(player);
    }
    
    public Boolean transferMoney(Player player, Player receiver, double money, boolean message) {
    	return playerEvents.transferMoney(player, receiver, money, message);
    }
    
    public Boolean openBank(Player player) {
    	return playerEvents.openBank(player);
    }
    
    private Double getPlayerAccount(Player player) {
    	return playerEvents.getPlayerBalance(player);
    }
    
    public Double getPlayerBalance(Player player) {
    	return playerEvents.getPlayerBalance(player);
    }
```