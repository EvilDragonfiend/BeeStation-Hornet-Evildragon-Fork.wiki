!dm
```
/proc/tell_type(dm_filter/thing)
    return thing.type

/datum/proc/tell_type()
    return type

/proc/main()
    var/obj/O = new()
    O.filters += filter(type="blur")
    var/F = O.filters[1]
    ("global", tell_type(F))
    ("datum", call(F, /datum/proc/tell_type)())
```