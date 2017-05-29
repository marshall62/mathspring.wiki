Quick Auth is a system for making it easier to author HTML5 math problems for Mathspring without relying on external software that becomes deprecated (like Flash and Edge have been). It has two major components: a mostly Filemaker-based authoring tool (for which instructions can be found on an [[Author's Guide to Quick Auth]]), and a Javascript (and a little Java) rendering system, which is described here.

# The Path of a Quick Auth Problem
A Quick Auth problem starts with [quickAuthProblem.jsp](../blob/master/woServer/resources/quickAuthProblem.jsp). This jsp is called in two different ways: 
1. Loading it in an iframe within the problem area of the tutor, which happens through [tutorhut.js::showQuickAuthProblem()](../blob/master/woServer/resources/js/tutorhut.js#L513), which sends a GetQuickAuthSkeleton event. In this case, the `previewMode` argument will be `false`.
1. As a preview through AdminGetQuickAuthSkeleton ([for example](http://tutor.mathspring.org/woj/WoAdmin?action=AdminGetQuickAuthSkeleton&probId=1466&teacherId=-1&reload=true)), in which case the jsp is called directly. In this case, the `previewMode` argument will be `true`.

Once we reach [quickAuthProblem.jsp](../blob/master/woServer/resources/quickAuthProblem.jsp), this page lays out the basic components of the problem (divs for hints, problem statement, problem figure, and various types of answers), and loads in the relevant Javascript files, and MathJax, which converts embedded LaTeX statements into pretty HTML elements.

Next I'll go over each of these Javascript files in order. Note that they all use the [Javascript Module Pattern](http://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.html) in order to make sure they keep their own variable namespaces and don't clash with the global namespaces of future scripts. First, a quick summary:

* [loadProblem.js](../blob/master/woServer/resources/js/quickAuth/loadProblem.js) requests the data for the problem from the server, and passes it to...
* [buildProblem.js](../blob/master/woServer/resources/js/quickAuth/buildProblem.js), which assembles the problem from the data, calling the next two scripts.
* [formatBuilder.js](../blob/master/woServer/resources/js/quickAuth/formatBuilder.js) handles the problemFormat specification, which determines how the blocks of the problem are oriented and styled (as produced by the [problem format editor](http://tutor.mathspring.org/woj/WoAdmin?action=AdminEditProblemFormat)).
* [problemUtils.js](../blob/master/woServer/resources/js/quickAuth/problemUtils.js) manages showing hints, shuffling answers, and responding to user input.
* [format2json.js](../blob/master/woServer/resources/js/quickAuth/format2json.js) converts between the problemFormat and an intermediary json format that formatBuilder uses.
* [formatEditor.js](../blob/master/woServer/resources/js/quickAuth/formatEditor.js) builds and manages the [problem format editor](http://tutor.mathspring.org/woj/WoAdmin?action=AdminEditProblemFormat). This is the one script that isn't used at all when displaying a problem (or preview) normally.

## [loadProblem.js](../blob/master/woServer/resources/js/quickAuth/loadProblem.js)

This is called from [quickAuthProblem.jsp](../blob/master/woServer/resources/quickAuthProblem.jsp)'s [body onload](../blob/master/woServer/resources/quickAuthProblem.jsp#L24), through the function [quickAuthLoadProblem.requestProblemData()](../blob/master/woServer/resources/js/quickAuth/loadProblem.js#L7), passing in the data from the servlet parameters, most notably `previewMode`, which keeps track of whether it's displaying a problem preview or in the tutor. `requestProblemData` sends a request to the server for the contents of the problem, as an `(Admin)GetQuickAuthProblem` event ([AdminHandler](../blob/master/woServer/src/edu/umass/ckc/wo/woserver/AdminHandler.java#L159) handles the admin version, and [TutorBrainHandler](../blob/master/woServer/src/edu/umass/ckc/wo/woserver/TutorBrainHandler.java#L252) handles the other one; these are separated for logging purposes). These both return by calling [buildProblem.js::build()](../blob/master/woServer/resources/js/quickAuth/buildProblem.js#L12).

## [buildProblem.js](../blob/master/woServer/resources/js/quickAuth/buildProblem.js)
The only function that gets called externally is [build()](../blob/master/woServer/resources/js/quickAuth/buildProblem.js#L12). This calls [formatBuilder.js::buildProblem](https://github.com/marshall62/mathspring/blob/master/woServer/resources/js/quickAuth/buildProblem.js#L31), then processes each body of text going into the problem statement, figure, answers, and hints. In the case of answers and hints it constructs the elements for those as needed. The bulk of the code in this file is dedicated to the text processing, which handles embedding images/video, problem parameters, and expressions of parameters.

## [formatBuilder.js](../blob/master/woServer/resources/js/quickAuth/formatBuilder.js) 
[buildProblem.js::build()](../blob/master/woServer/resources/js/quickAuth/buildProblem.js#L12) calls this module's [buildProblem()](../blob/master/woServer/resources/js/quickAuth/formatBuilder.js#L30). First it calls [format2json.js::problemFormatToJson()](../blob/master/woServer/resources/js/quickAuth/format2json.js#L16) to converts the problemFormat string into a JSON format that contains the hierarchical structure of problem blocks (the hierarchy comes in because blocks are organized into columns and sometimes sub-columns). This JSON format is then explored recursively with [buildProblemBlocks()](../blob/master/woServer/resources/js/quickAuth/formatBuilder.js#L44) and its helper [buildProblemColumn()](../blob/master/woServer/resources/js/quickAuth/formatBuilder.js#L122) to build the HTML divs of the problem and set their style.

## [problemUtils.js](../blob/master/woServer/resources/js/quickAuth/problemUtils.js)
TODO  
Manages showing hints, shuffling answers, and responding to user input.

## [format2json.js](../blob/master/woServer/resources/js/quickAuth/format2json.js)
TODO  
Converts between the problemFormat and an intermediary json format that formatBuilder uses.

## [formatEditor.js](../blob/master/woServer/resources/js/quickAuth/formatEditor.js)
TODO  
Builds and manages the [problem format editor](http://tutor.mathspring.org/woj/WoAdmin?action=AdminEditProblemFormat). This is the one script that isn't used at all when displaying a problem (or preview) normally.