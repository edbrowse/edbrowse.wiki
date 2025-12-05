Here is a simple script to find files in the edbrowse cache that are not
referenced by the cache. They are stale and can be removed.
This should not happen, but ya never know.

    cx=control??
    cut -f2 $cx | sort > v1
    echo [0-9]* | tr ' ' '\12' | sort >v2
    comm -13 v1 v2
    rm v1 v2
