[wiki](https://en.wikipedia.org/wiki/Push_technology#Long_polling)

    Bot Client                        API Server
        +>>>>> getUpdates(_timeout_) >>>>>+
                                          |-+
     (waiting)                            | | (less than _timeout_)
                                          |-+ (got some Updates)
        +<<<<<<<<< return Updates <<<<<<<<+
        +>>>>> getUpdates(_timeout_) >>>>>+
                                          |-+
                                          | |
     (waiting)                            | | (equal to _timeout_)
                                          | |
                                          |-+ (yet not got any Update)
        +<<<<<<<<<<<< return [] <<<<<<<<<<+

The *timeout* should not be set too big if your bot is in a bad net environment.
