## About Scenes

A scene is a rendered group of [[elements|Element]]. Only one is rendered at a time, but may be re-used between any number of [[sessions|Session]].

## Details

Scenes are only reference data. They consist of a simple JSON file with a list of elements and their positions. When a session is started, the scene data is copied, so any changes to element position don't change the original scene.

### JSON File Structure

    {
        "name": "Red vs Blue",
        "elements": [
            {
                "name": "scroreboard",
                "top": 10,
                "left": 10
            },
            {
                "name": "twitter-feed",
                "top": 1060,
                "left": 0
            }
        ]
    }