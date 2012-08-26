This partly just so I can think out loud a bit.  Feedback and/or patches and/or ideas welcome :)

## 1.7.x:

The work to relayout the FS (/srv/gdnsd/ stuff) has been complete for a while.
The zone reloading stuff for rfc1035 zonefiles looks complete to me now, but needs manual testing (and perhaps more testsuite tests as well, although I'm not sure how to structure those yet given the timing dependencies...).  The final verdict on subzones is that they get loaded into memory, but are hidden by any extant parent zone until that parent zone is deleted.

The ztree code really begs for better status output, and reading syslog lines is woefully insufficient for tracking the rather complex state things can get into.  Probably need another HTTP status page that's just for zone info (which zones are currently available for query, from what sources, and what alternate sources and/or subzones are being hidden by a given zone).  Probably need to roll this into the longer-term work to provide a real admin API of some kind and make the HTTP stuff subsidiary to that code/data (and use a real http library instead of the raw text homebrew crap that's used now).

### Timeline:

1.7.x has already dragged on longer than I'd like, mostly for my lack of time to work on it.  I'd really like to get all of the currently-outstanding feature requests that are of reasonable scope merged into it, though.  I think it will just have to drag on a bit longer.  Most of the features in the Issues list now should be doable, they're all relatively trivial compared to the zone reload work.  If possible I'd like to get them all into this cycle unless one of them starts looking like a huge project.  I'm going to create a few new issues today as well from my local notes of "things to remember"...