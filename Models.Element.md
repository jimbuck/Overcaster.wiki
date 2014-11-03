## About Elements

An element is a rendered item in a scene. It is built within a `div` tag of HTML, but can contain any content that supports embedding.

Created with HTML, CSS, and JS; an element can be modified during the stream by the [[Editor|Models.Editor]] that was created for it.

## Details

Elements will contain an `element.json` file that includes author information, editor reference, and other app-related data.

### Filesystem Format:

    /Elements
        /ScoreBoard
            element.json
            scoreboard.html
            scoreboard.css
            scoreboard.js
            /editor
                editor.html
                editor.css
                editor.js