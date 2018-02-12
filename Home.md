# A new Ruby Gem is being polished in support of productivity!

## Ever knew what you were looking for in the code...

You know the area it is in somewhere and what is around it but you just don't see it?

### This Gem is for you.

The README shows a simple example but the real power comes from these steps.

1. Search on what you are looking for
2. Search on what you know is around it
3. Select the excluded lines near those things
4. Confirm you found what you were looking for! 

## I know how fast and powerful this is as I used it for decades and sorely missed it.

Fully functioning it will do insert, repeat, find, delete, select (include) as documented.
Both as line commands i999 and block commands (dd for block delete) as follows:

========0====5====1====5====2====5====3====5====4====5====5====5====6====5=
--------------- -------------------------------------------- 2 lines excluded -----------------------------------------------
00000003 Cucumber                                                                                               
i999--------- -------------------------------------------- 3 lines excluded -----------------------------------------------
dd000008 Cucumber                                                                                               
dd----------- -------------------------------------------- 1 lines excluded -----------------------------------------------
00000010 Cucumber                                                                                               
00000011 Cucumber                                                                                               
s1----------- -------------------------------------------- 1 lines excluded -----------------------------------------------
========0====5====1====5====2====5====3====5====4====5====5====5====6====5=
--------------- -------------------------------------------- 25 lines excluded ----------------------------------------------
00000026     text_lines.each do |line_num, text|                                 # read the file line by line
00000027       text_lumps = text.split(" ")                                      # split up each line into lumps
--------------- -------------------------------------------- 2 lines excluded -----------------------------------------------
00000030           text_area.store(line_num, ["before", exclude_count])          # no, write out excluded line count
--------------- -------------------------------------------- 21 lines excluded -----------------------------------------------
00000032         text_area.store(line_num+1, ["text", text])                     # lump found, write out this line
--------------- -------------------------------------------- 6 lines excluded -----------------------------------------------
00000039       exclude_count += 1 unless text_lumps.include?(exclude)            # if no lumps matched this_one in this line
--------------- -------------------------------------------- 17 lines excluded ----------------------------------------------
