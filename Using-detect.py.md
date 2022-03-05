**banddtct: banding detection via bandmask**

This function uses a mask to highlight areas with little variation, i.e. flats with no grain.  It works better on grainier sources where banding and blocking are combined with a lack of grain.  It simply writes out frames in which the mask exceeds a minimum threshold while still being below the maximum threshold.  The parameters are:

    banddtct(clip, output="banding-frames.txt", thr=150, hi=0.90, lo=0.10, trim=False, cycle=1, merge=True,
             min_zone_len=1, tolerance=0, check_next=True, diff=0.10, darkthr=4096, brightthr=60160, blankthr=None, debug=False)
These do the following:
* **thr**: the maximum variation for something to be picked up as banded; the higher this is, the more will be detected.  Decent default values for live action are 100-200, 10-75 for anime.
* **hi**: the maximum threshold, which is used to filter out black frames, credits et cetera; changing this won't usually be necessary.  If you find that some skies are being ignored, raise this.
* **lo**: the minimum threshold, which is used to determine when a frame can be considered to include banding.  If there are small banded areas that are missed by the default, lower this.  Raising this is a bit like raising thr.
* **trim**: if True and cycle > 1, adds a SelectEvery call.
* **cycle**: allows setting SelectEvery(cycle=cycle, offsets=0).  This *can* speed things up, but beware that because frames need to be decoded, this isn't that insanely helpful.  If you want to use your own SelectRangeEvery call or whatever, still set cycle, but set trim=False!
* **merge**: whether to merge the detected frames into zones (start end) in a separate file.
* **min_zone_len**: minimum number of consecutive frames for merge to consider a zone.
* **tolerance**: sets additional tolerance for zone detection; if detected frames are cycle + tolerance apart, they'll be merged into a zone.
* **check_next**: whether to check the next frame with more lenient settings to make sure zones are picked up properly.
* **diff**: difference from previous frame for check_next.  This is a budget scene change detection.  If the next frame is too different from the previous one, it won't use the lenient detection settings.
* **darkthr**: threshold under which pixels will be ignored.  If you want use an 8-bit value, shift it to 16-bit via e.g. 16 << 8.
* **brightthr**: threshold above which pixels will be ignored.
* **blankthr**: threshold under which changes will be ignored.  I haven't tested it yet, but this with a higher pix could be useful for anime.
* **debug**: setting this to True will output the currently used bandmask in the input clip's format with the current frame's value printed in the top left corner; if it falls between the thresholds, the text will turn from green to red.

**dirtdtct: dirty line detection**

This simply crops lines and checks the difference to the next line.  Stronger dirty lines are obviously significantly easier to detect.
    dirtdtct(clip, output="dirty-frames.txt", left=None, top=None, right=None, bottom=None, thr=.1, trim=False,
             cycle=1, merge=True, tolerance=0)
* **left, top, right, bottom**: which rows/columns to look at.  For column 1919, set right=0, right=1 for 1918 etc.
* **thr**: minimum difference for it to be considered a dirty line.  Set way lower for live action (something like .01 for weak dirty lines, around .05 for stronger ones).  Lower means more gets picked up.
* Rest are equivalent to banddtct.

**Using the functions**

Using these is very simple.  Import or copy-paste the function into a .vpy or .py script, import your source, and perform the function on them:

    import vapoursynth as vs
    core = vs.core
    from awsmfunc import banddtct
    
    src = core.ffms2.Source("/path/to/trash/source.mkv")
    banddtct(src)
Now, in your terminal, navigate to where you saved this file and run the script:
    $ python detect_banding.vpy
This will take a while, so sit back and relax for a bit.  Once it's done, it will print information on number of frames checked, time elapsed, detected frames, and merged filename.  If affected frames are detected, .txt files will be created in the current folder.

If you've found that you'd like to use a different `tolerance` or `min_zone_len` to combine your frames into zones, simply run `merge_detections` over the `banding-frames.txt` file:
    from awsmfunc import merge_detections
    merge_detections("banding-frames.txt", "merged-banding-frames.txt", min_zone_len=24, tolerance=12