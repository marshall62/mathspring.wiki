The basic idea of a servlet is that it provides a framework for requesting pages through a Java-based server application. In Mathspring we have two main servlets, [WoTutorServlet](../blob/master/woServer/src/edu/umass/ckc/wo/woserver/WoTutorServlet.java) (which handles the student side) and [WoAdminServlet](../blob/master/woServer/src/edu/umass/ckc/wo/woserver/WoAdminServlet.java) (which handles the teacher and admin side).

When you enter a Mathspring URL, it's composed of these parts:

`http://tutor.mathspring.org/woj/<ServletName>?action=<EventName>&<ServletParamName1>=<ServletParamValue1>&...`

For example, the problem format editor URL:

`http://tutor.mathspring.org/woj/WoAdmin?action=AdminEditProblemFormat&problemId=1402`

This will call the [WoAdminServlet](../blob/master/woServer/src/edu/umass/ckc/wo/woserver/WoAdminServlet.java), with the event [AdminEditProblemFormatEvent](../blob/master/woServer/src/edu/umass/ckc/wo/event/admin/AdminEditProblemFormatEvent.java), which gets passed from [WoAdminServlet::handleRequest()](../blob/master/woServer/src/edu/umass/ckc/wo/woserver/WoAdminServlet.java#L56) to [AdminHandler::handleEvent()](../blob/master/woServer/src/edu/umass/ckc/wo/woserver/AdminHandler.java#L63), which will then decide what to do based on the event. In this case, it will call [EditProblemFormatHandler::handleEvent()](../blob/master/woServer/src/edu/umass/ckc/wo/handler/EditProblemFormatHandler.java#L21), which forwards back a servlet request to use [editProblemFormat.jsp](../blob/master/woServer/resources/teacherTools/editProblemFormat.jsp), with some data it passes in as attributes, to build an HTML page for the client.

So, the overall flow can be characterized as:
* Client sends a request to a `Servlet`, with an `ActionEvent` and some `ServletParams`.
* `Servlet` passes `ActionEvent` to a `Handler`.
* `Handler` does any server-side processing required, then forwards a `ServletRequest` with a `jsp` and some `Attribute`s.
* `jsp` builds an HTML page with the provided `Attribute`s.
* Client receives the HTML page, which may have some client-side javascript processing, as specified in the `jsp`.

Note that not all of these events are passed in as user-obvious URLs; some are loaded in iframes (in the case of problems and some dialogs) or even hidden through javascript event listeners.