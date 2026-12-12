# Guitar Tab View for REAPER

**Public beta · v2.28**

A Lua ReaScript for viewing six-string guitar tablature, notation, chord positions, and the fretboard for the active take of the first selected MIDI item. The window follows item selection and uses the project's tempo and time signatures for its ruler.

## Compatibility

**Tested on REAPER 7.86 on Windows.**

If you try Guitar Tab View on macOS or Linux, please [report your results in a GitHub issue](https://github.com/sprill22/reaper-guitar-tab-view/issues/new). Include your OS and REAPER versions, and let us know what worked or what went wrong.

## Load the editor

1. In REAPER, open **Actions > Show action list** and select the **Main** section.
2. Click **New action > Load ReaScript** and select `Guitar Tab View.lua` from this folder.
3. Run **Script: Guitar Tab View.lua**. You can assign it a shortcut from the Action List.
4. Select a MIDI item, or select a track and click **New MIDI item** in the editor. A new item uses the REAPER time selection if one exists. Otherwise it starts at the edit cursor and ends at the next barline.

If you registered the earlier script under its old filename, load the renamed script and reassign any shortcut you want to use. The script uses built-in REAPER APIs. Route the track to a software or hardware instrument to hear the MIDI.

The toolbar groups playback, view and zoom, note entry, guitar setup and fingering, and display preferences from left to right. Use **#/b** to choose **Auto**, **Prefer sharps**, or **Prefer flats**. Auto uses MIDI key signature events or the take's active major or natural-minor scale when available. Spelling applies to staff pitches and chord roots and bass notes. As the window narrows, button groups wrap to the next row. Hover over a button for a short description.

## Edit tablature

Choose **Fingering > Left-handed view** to mirror the chord diagrams and move the fretboard nut to the right. Clicks and drags follow the mirrored fret positions. Tab, notation, and the low-to-high grip text in the Position menu keep their usual order. The view preference is remembered between launches.

Use **Fingering** to disallow open strings or set a maximum stretch. The span is the difference between the lowest and highest fretted notes sounding together. Frets 3 through 7 have a span of 4. These preferences apply to automatic fingering and Position choices. Saved string choices remain fixed. Pitches that cannot fit the limits appear as **Unplaced** and remain in the MIDI take.

| Task | Control |
| --- | --- |
| Add a note from the fretboard | In either view, click the ruler or an empty timeline position. Then click a string and fret at the bottom. Click beside the nut, on the side away from the frets, for an open string. |
| Enter a fret with the keyboard | Click an empty time position on a string, type a fret from 0 to 24, and press Enter. |
| Change a fret | Click the note, type the new fret, and press Enter. |
| Move a note on the fretboard | Drag a sounding note to another string or fret. The pitch follows the destination and the note keeps its original timing. Drop outside the fretboard to cancel. |
| Delete a fretboard note | Click a sounding note and press Delete, or right-click it and choose **Delete note**. |
| Set a chord root | Right-click a sounding fretboard note and choose **Set [note] as chord root**. Use **Use automatic chord root** in the same menu to clear the choice. |
| Enter a chord | Click additional strings and frets without moving the timeline cursor. The chord diagram updates as notes are added. |
| Choose a chord position | Select a chord box or note and click **Position**, or right-click it and choose a position. The listed frets run from low E to high E in standard tuning. Choose **Automatic fingering** to clear the saved string choices at that onset. |
| Move the entry cursor | Use the arrow keys. |
| Move a note in time | Select it and press Shift + Left or Right. Each press moves it by the current grid division. |
| Move a note to another string | Select it and press Shift + Up or Down. The pitch is kept and the fret is recalculated. |
| Change duration | Use **Length**. With a placed note selected, this also resizes that note. |
| Delete or deselect | Press Delete to remove the selected note. Press Esc to clear selection and pending digits. |
| Undo or redo | Use Ctrl+Z and Ctrl+Shift+Z or Ctrl+Y on Windows, or REAPER's Edit menu. |
| Set tuning | Use **Tuning** for Standard, Drop D, Half Step Down, D Standard, or custom MIDI pitches from string 1 through string 6. |
| Set playback for new notes | Use **MIDI** to set the channel and velocity for new notes. Existing notes retain their channel and velocity when edited. |

Tuning, entered string assignments, and manual chord roots are stored with the take. Save the REAPER project to keep them. Changing tuning recalculates the frets for the existing MIDI pitches. For MIDI without saved string assignments, the editor fits simultaneous notes as a chord and favors compact fret spans with bass notes on lower strings. For adjacent chords with the same number of voices, it also favors keeping voices on the same strings and reducing hand movement. MIDI pitch alone can fit several frets and strings, so use the position menu when you want a specific grip. The menu labels a grip by its lowest fretted note and lists all-open grips under position 1. For example, C3, G3, B-flat3, and E-flat4 in standard tuning display as x3534x from low E to high E. Notes that cannot be fitted show in the **Unplaced** lane and can be selected for deletion or reassignment. A MIDI editor edit to a note's onset, pitch, or channel can cause the editor to infer its string again.

For pooled MIDI items, the MIDI source remains shared and string assignments are stored per take. Use an independent source if you want MIDI edits to affect only one item. Locked items and items extended into repeated source loops are view-only.

## Read the chord diagrams

Choose **Position > Advanced chord tensions** on a chord to see the tensions sounding at its onset and common additional tensions for the chord family. Earlier notes that are still sounding are included. The analysis uses the manual root when set and can infer an unambiguous dominant seventh root for a voicing outside the chord-name list. The suggested tensions depend on the musical context. Viewing the analysis leaves the chord label, fingering, and MIDI intact.

The chord strip displays a vertical six-string diagram when a new note starts and at least two distinct pitch classes are sounding. Single notes, unisons, and octave doubles appear in tab and on the fretboard without a chord box. Held notes count toward the chord until their MIDI note-off, and their strings stay fixed when you choose a position for the new notes. Strings run from low to high, left to right in the right-handed view and right to left in the left-handed view. A filled dot marks a fretted note, a hollow circle marks an open string, and an x marks an unused string. Diamonds mark every instance of the named chord root. A hollow diamond marks an open-string root. The fret label on the left identifies the top fret. Fret numbers and inlays sit behind the fingering. A name above the diagram identifies common chord shapes and inversions. When the pitch set has no recognized name, the strip shows its notes. A manually chosen root applies at that chord onset. If the pitches match a chord with that root and the lowest sounding pitch differs, the label includes the bass after a slash, such as G/B. With a manual root, a recognized chord in the upper notes can also be named over a separate bass, such as C/F#. With an unrecognized pitch set, the label identifies the chosen root in the note list.

Repeated attacks of the same notes and fingering share one diagram in the visible passage. A change in pitches, fingering, or chord root starts a new diagram. A passage with only one pitch class also ends a run. Each chord change has a marker. In the score, chord boxes are spaced apart and extra changes appear as markers in dense passages. Hover over a marker or select a note to see its diagram. During playback, the score shows the current chord even if its diagram was collapsed into a marker. Click a box or marker to select and seek to the chord. Choose **Position** or right-click the box to switch positions. Chords with pitches that could not be assigned to a string show the count below the diagram.

Use **Theme** to choose Light, Dark, Monochrome, or Follow REAPER theme. Under **Theme > Accent hue**, choose a preset or enter a hue from 0 to 359 degrees. It colors selections, the playhead, and fret markers in color themes. **Default teal** restores the original accents. Monochrome uses dark neutral backgrounds with light notation and tab. The editor remembers your choice.

## View notation and the fretboard

Toggle **Notation** to switch between the score view and the duration-bar tab view. In the duration-bar view, the horizontal string lines taper from thickest on string 6 to thinnest on string 1. The **Scale** button beside Notation resizes the staff, tab, and chord diagrams from 75% to 150%. Score text and graphics are drawn at the selected pixel size. The toolbar and fretboard keep their size, and the **+ / −** zoom controls set how many bars fit per row. Each score row starts with a ruler, then shows the chord diagrams, treble notation, and compact tab. Chord diagrams use the same monochrome styling as the notation and tab, with diamonds distinguishing roots. Rows wrap at measure boundaries and keep all three on the same score page. Scroll vertically with the mouse wheel or scrollbar to see the full selected MIDI item. Click the overview to jump to a later section and use Ctrl + wheel to change the number of bars per row. With Follow on, playback brings the current row into view. Named REAPER markers and region starts appear above the chord diagrams. Click a note in either lane to select the same MIDI note. Notation shows written guitar pitches one octave above sounding pitch, with note values approximated from MIDI durations. Sustained MIDI notes crossing barlines use tied noteheads. Consecutive short notes within a beat share beams, and gaps in the MIDI are shown as rests when there is room. The score follows the project meter and shows the tempo at the first visible bar.

The fretboard along the bottom shows the strings and frets that are sounding at the playhead. The current chord box highlights at the same time. When stopped, click a chord box or a note to preview its fingering, or click the ruler to preview that point in the item. Diamonds mark chord roots.

## Navigate the timeline

Choose **Grid > Follow arrange grid** to use the current project's arrange grid in both views. The ruler, snap positions, and horizontal arrow steps follow changes to the arrange division, swing, and measure grid. Choose a fixed division in the same menu to use a local grid.

- The ruler displays project bars, beats, and grid ticks. Click it to place the entry cursor on the current **Grid** and move the REAPER edit cursor to the same position.
- Use **Play** or Space for transport, and **Follow** to keep the playhead in view while it is inside the selected item.
- Scroll to pan, or use Ctrl + wheel to zoom at the pointer. The **−**, **+**, and **Fit** buttons control zoom. Drag on the upper overview bar to navigate a long item.
