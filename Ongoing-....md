Some bigger changes are to do to reach release 8.6.1.

### Independency from external widget sets ...
vTcl used BWidgets for internal functionality and depends on a BWidgets release (1.3.1)
that was fiddled to work with vTcl. This was a real bad situation.

==> Ongoing work


### Iwidgets integration ...
The Iwidget widget wrappers are for Iwidgets 1.5 and thus pretty outdated.
The widget wrappers (*.wgt) in vTcl do not work, though.
There is some work needed to rewrite and adopt newer Iwidgets (4.x).

==> Not started.

### Tablelist integration ...
Same as the Iwidgets integration.
Tablelist wrappers are fairly outdated and thus the application crashes on
startup when the tablelist widget is used.
There is some work to do adopt a newer tablelist widget (5.15) to vTcl.

==> Not started. 
