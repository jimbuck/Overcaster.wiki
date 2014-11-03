## About Editors

An editor is a special component that is used to manipulate [[Elements|Models.Element]] during a broadcast.

Created with HTML/CSS/JS, an editor typically contains buttons, textboxes, and other various inputs that allow the director to modify the owner element.

## Details

Editors are stored underneath the element they manage.  While they are not shared, editors may be copied from one element to another for easier re-use.

### Filesystem Format:

<pre>
/Elements
    /ScoreBoard
        element.json
        scoreboard.html
        scoreboard.css
        scoreboard.js
        /editor
            <b>editor.html
            editor.css
            editor.js</b>
</pre>