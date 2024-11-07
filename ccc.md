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
    BENCH_PHASE("global", tell_type(F))
    BENCH_PHASE("datum", call(F, /datum/proc/tell_type)())
```