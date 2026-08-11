# Flowchart:

<pre>

┌──────────────────────────────────────────────────────────────┐
│             User Session (Update, Delete, Insert)            │     
│                    Generate Redo + undo                      │     
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────┐             ──────────▶  Rollback
│  Undo Segment (store before image data    │           /
│         used by transactions              │ ─────────● 
└───────────────────────────────────────────┘           \
                               │                          ──────────▶  Read consistancy
                               ▼
┌──────────────────────────────────────────────────────────────┐
│             Undo Tablespace (Contains undo segments          │   
│                  Datafiles store undo blocks                 │ ───────────▶ ORA-01555 risk
└──────────────────────────────────────────────────────────────┘
                               

</pre>
