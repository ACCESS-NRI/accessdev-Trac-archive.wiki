# Ancillary file modification

## Editing land sea masks

~access/apps/pythonlib/mask_edit.py is a GUI editor for land sea masks. To use it on raijin

```
module use ~access/modules
module load iris
python ~access/apps/pythonlib/mask_edit.py -i maskfile [-m mapres] [-o output file]
```

Map resolution can be a (GA Australian), l (global low res), m (global medium res) or h (global high res). The output is a list of changed points that can be used by the Central Ancillary Program when regenerating a mask. The mask file itself is not changed. All the other ancillaries will have to be regenerated with the new mask anyway and the list of changed points is more convenient for keeping under version control.

The program displays a matplotlib window which can be panned and zoomed using the normal controls. Clicking on the map will flip the status of a grid box. If nothing happens, you've probably still got the zoom tool selected. Undo by clicking again to flip it back. When done, close the window and a list of changed points will be created. For sample output for adding Fiji to N512 see https://accessdev.nci.org.au/trac/ticket/165#comment:3. 

The land sea mask is calculated from the IGBP 1 km land cover dataset. This has navigation problems and may be up to a couple of km off in some regions (and the offset varies geographically). There are also problems with the GSHHS coastline dataset (​http://www.ngdc.noaa.gov/mgg/shorelines/gshhs.html) that iris and basemap. This also has errors of up to 1 km around Australia (not simply a datum error because it isn't consistent). https://accessdev.nci.org.au/trac/wiki/access/IrisExamples#Usingalternatecoastlines. 

For very high resolution Australian grids you should use the -m a option which uses the GA coastline data.
# Attachments

- [mask_edit.png](https://accessdev.nci.org.au/trac/attachment/access/AncillaryFileModification/mask_edit.png)
