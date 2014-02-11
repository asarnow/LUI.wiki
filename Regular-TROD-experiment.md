## General steps
1. Load or generate calibration file
2. Load or generate times file
3. Select experimental scheme (see below)
4. Run scheme w/ specified times
    * Display incoming data to plotting area
    * Incrementally save incoming data to file

## Experimental schemes
### Basic TROD
`for each time point t:
    Set B delay to t
    for 1 to no. averages:
        Collect flash
        Collect trans
        Diff flash and trans
        Display diff and write to data file`
__Note: 'time' and 'average' loops can be swapped?__