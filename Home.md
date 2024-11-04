?compile
```
#define DEFINE__LAZY_CONST__(_constName, _constVal) /datum/lazy_const/var/_constName = _constVal

DEFINE__LAZY_CONST__(ITEM_ACID_IMMUNE,	1<<0)
DEFINE__LAZY_CONST__(ITEM_FIRE_IMMUNE,	1<<1)
DEFINE__LAZY_CONST__(ITEM_LAVA_IMMUNE,	1<<2)

/// path of LAZY_CONST, to get initial value
#define DLC /datum/lazy_const

/datum
	var/list/testlist = list(\
	DLC::ITEM_ACID_IMMUNE, \
	DLC::ITEM_FIRE_IMMUNE, \
	DLC::ITEM_LAVA_IMMUNE)

/proc/main()
	world.log << "all good"
	world.log << DLC::ITEM_ACID_IMMUNE
```