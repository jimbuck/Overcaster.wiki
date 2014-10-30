## About Overcaster

Overcaster is a cross-platform application to create, manage, and broadcast HTML5 content in real time.  The primary usage and inspiration for it was from [Open Broadcaster Software](https://obsproject.com/) (OBS) and the [Browser Source Plugin](https://obsproject.com/forum/resources/clr-browser-source-plugin.22/). OBS is live streaming software, allowing a user to share live content over the internet. The Browser Source plugin provides the ability to render web pages in the stream. Overcaster can design, manipulate, and serve layered UI's to be used by OBS during a stream (or any other application).

An example of this "layered UI" would be for any news/sports television program. Throughout the broadcast they render their logo, a news ticker, possibly the weather, and details of the current story.

Behind the scenes it's really just a fully customizable and controllable web page with a transparent background. When layered on top of other media you get a beautifully rendered UI that is easy to customize and animate.

## Goals of Overcaster

 - Create and manage web-based [[Components|Models.Component]] for using in a scene.
  - Components are made of an [[Element|Models.Element]] and an [[Editor|Models.Editor]].
 - Create and manage [[Scenes|Models.Scene]] composed of multiple components, which can be used across multiple sessions and edited at any time.
 - Broadcast scenes by creating a [[Session|Models.Session]]
  - Sessions are composed of multiple scenes
  - Broadcasts can be saved, exported, and imported for easy transfer between users. 