

    Interactive : https://www.regextester.com/

    https://developer.gimp.org/api/2.0/glib/glib-regex-syntax.html
    https://en.wikipedia.org/wiki/Regular_expression
    https://www.regextester.com/96872


    https://www.datacamp.com/community/tutorials/python-regular-expression-tutorial?utm_source=adwords_ppc&utm_campaignid=1455363063&utm_adgroupid=65083631748&utm_device=c&utm_keyword=&utm_matchtype=b&utm_network=g&utm_adpostion=1t1&utm_creative=278443377083&utm_targetid=aud-299261629574:dsa-473406579035&utm_loc_interest_ms=&utm_loc_physical_ms=1028580&gclid=EAIaIQobChMIxsHH9sr23gIVhoiRCh1OXwlWEAAYASAAEgIPX_D_BwE


    . : A period. Matches any single character except newline character.
            Ex: re.search(r'Co.k.e', 'Cookie').group()  --> Cookie

    \w : any single letter/digit/underscore

    \W : any single not letter/digit/underscore

    \s : single space

    \t : tab

    \n : new line

    \d : single digit

    ^  : at the start of the string     Ex:  ^eat  :  eat eat eat eat eat

    $  : at the end of the string       Ex:  eat$  :  eat eat eat eat eat

    [abc] : match a or b or c
    
    [a-z0-9] : match a ... z or 0...9

    \ : ex \\\\ give \\

    + : Checks for one or more characters to its left. Ex : o+ : ooooo

    * : Checks for zero or more characters to its left. Ex: a* : aaaa

    ? : Checks for zero or one to its left. 
           Ex: Nov(ember)? : matches Nov and November



    - (?<=period_1_)(.*)(?=.ssa)  This extracts the part between "period_1_" and ".ssa".


    re.search('(?<=class=")(.*)(?="></span>)',str(s)).group(1)




    - [hc]at matches "hat" and "cat".

    - .at matches any three-character string ending with "at", including "hat", "cat", and "bat".


    -  * :  Matches the preceding element zero or more times

    - (a|b)* denotes the set of all strings with no symbols other than "a" and "b", including the empty string: {ε, "a", "b", "aa", "ab", "ba", "bb", "aaa", …}

    - ab*(c|ε) denotes the set of strings starting with "a", then zero or more "b"s and finally optionally a "c": {"a", "ac", "ab", "abc", "abb", "abbc", …}
