You can use SVG Emoji2 now! You just need to make sure to use a stable release. You can find these in the `/src/stable/` folder. So far the latest stable version supports 9 emoji's. They are not the best (EmojiOne might be better), but they come with a script that emojifies your whole page (EmojiOne does not have that). I think that they are better then SVG Emoji1 but if anyone does not agree they can post it in the issues.

Now to talk about how to use SVG Emoji2 Stable. Like the last SVG Emoji all you have to do is link to a JS Script. Unlike the old SVG Emoji, the new version does not require any jQuery (You only have to link to one file!). In the stable version you <b>have</b> to put the Script at the bottom of your HTML page. So here is the HTML code:

    ...
            <script src="https://rawgit.com/csf30816/SVG-Emoji2/master/src/stable/emojify.min.js"></script>
        </body>
    </html>

But if you do not mind a couple bugs or glitches and want a better system try using this code at the bottom of your page:

    ...
            <script src="https://rawgit.com/csf30816/SVG-Emoji2/master/src/popup-test.js"></script>
        </body>
    </html>

> <b>Remember</b>: Put it at the bottom!

If you need any assistance just ask in the issues.

# Emoji Codes
1. Slightly Smiling Face<br>`:)`, `:slight_smile:`
2. Smiling Face<br>`:smile:`
3. Grinning Face<br>`:grinning:`, `:D`
4. Slightly Frowning Face<br>`:frowning2:`, `:(`
5. Frowning with Open Mouth<br>`:frowning:`
6. Open Mouth<br>`:open_mouth:`, `:O`
7. No Mouth<br>`:no_mouth:`
8. Stuck out Tongue<br>`:stuck_out_tongue:`, `:P`
9. Neutral Face<br>`:neutral:`, `:|`
10. Angry Face<br>`:angry:`
11. Raging Face<br>`:raging:`, `:rage:`
12. Winking Face<br>`:wink:`, `;)`