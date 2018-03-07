Search is implemented using [lunr js](https://lunrjs.com/). The search code lives in `static/javascripts/application.js` and the action of creating the index occurs in the `Gruntfile.js`.

The search index lives at `static/js/lunr/PagesIndex.json` and is rebuilt with each deployment.

