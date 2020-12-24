# API Documantation

### Uses:
``use supercrafter333\BlockAPI\API\BlockAPI``

### API:
**Managers:**
- BlockManager:
``BlockAPI::getBlockManager($player)``
_With the BlockManager you can use functions to Block a Player!_
- UnblockManager:
``BlockAPI::getUnblockManager($playernameasstring)``
_With the UnblockManager you can use functions to Unblock a Player! The playername must be a string!_
- ConfigurationManager: *(unimportant)*
``BlockAPI::getUnblockManager($playernameasstring)``
_With the Configuration manager you can change anything in the Configuration! This Manager is unimportant!_

**BlockManager:**

_Please set `BlockAPI::getBlockManager($player)` in front of all code lines here!_
- Block a player:

``setBlocker($blockernameasstring)`` _Set the name of the Blocker! The name of the Blocker must be a string!_

``setBlockReason($reasonasstring)`` _Set the Block/Ban reason! The blockreason must be a  string!_

``setBlockTime($amountasstring, $dateformatasstring)`` _Set the Block/Ban reason! The blockreason must be a  string!_

``getBlockTime()`` _Get the Time to Unblock!_

``getBlocker()`` _Get the name of the Blocker!_

``getReason()`` _Get the reasonm of the Block!_

``checkBlockStatus($player)`` _Check if the player is blocked or not blocked! Not Blocked: true  Blocked: false_

Block Example:
```php
$amount = $args[];
$reason = $args[];
BlockAPI::getBlockManager($player)->setBlockTime($amount, "minutes");
BlockAPI::getBlockManager($player)->setBlockReason($reason);
BlockAPI::getBlockManager($player)->setBlocker($player);
$blockmgr = BlockAPI::getBlockManager($player);
$player->close("", "You was blocker\nBlocker:" . $blockmgr->getBlocker() . "\nReason:" . $blockmgr->getReason() . "\nBlocket to:" . $blockmgr->getBlockTime());
```
checkBlockStatus Example:
```php
if(BlockAPI::getBlockManager($player)->checkBlockStatus($player) == true) {
    BlockAPI::getUnblockManager($playernameasstring)->unBlock();
}
```

**UnblockManager:**

_Please set `BlockAPI::getUnblockManager($playernameasstring)` in front of all code lines here!_

``checkBlockStatus($playernameasstring)`` _Check if the player is blocked or not blocked! Not Blocked: true  Blocked: false_

``unBlock($playernameasstring)`` _Unblcok a player! Was unblocked: true  Was not blocked: false_

Unblock example:
```php
if(BlockAPI::getUnblockManager($playernameasstring)->checkBlockStatus($playernameasstring) == true) {
    BlockAPI::getUnblockManager($playernameasstring)->unBlock();
}
```

**Do you have Questions? Contact me on Discord: supercrafter333#4062**