<html>
<head>

<meta http-equiv="content-type" content="text/html; charset=UTF-8">
<title>How to use nib files with DarwinKit</title>
</head>
<body>
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
<p style="line-height: 100%; margin-bottom: 0in"><font size="+2"><b>
How to use nib files with DarwinKit<br>
</b></font></p>
<p style="line-height: 100%; margin-bottom: 0in">
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
</p>
<p style="line-height: 100%; margin-bottom: 0in">
<title></title>
<meta name="generator" content="LibreOffice 7.5.3.2 (MacOSX)">
<style type="text/css">
@page { size: 8.5in 11in; margin: 0.79in }
p { line-height: 115%; margin-bottom: 0.1in; background: transparent }</style><u><br>
</u><u>Assumptions made in this tutorial</u><br>
</p>
<ul>
<li>Have Xcode installed</li>
<li>Have DarwinKit installed<br>
</li>
<li>Using Go 1.18 or higher</li>
<li>Running Mac OS</li>
</ul>
<p><br>
<u>System Requirements</u><br>
</p>
<ul>
<li>Xcode version: unknown<br>
</li>
<li>Mac OS version: unknown<br>
</li>
<li>Go version: 1.18 or higher</li>
</ul>
<p><br>
Do you like to program in Go? <br>
Do you want to make programs for Mac OS (or another Apple
operating system)? <br>
Do you want your applications to be disk space and RAM efficient?<br>
Do you want to use the AppKit framework to make your application's
GUI? <br>
Do you want to create an user interface with drag and drop ease?</p>
<p>If you said yes to these questions then you are in the right
place.<br>
</p>
<p>
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
</p>
<p>
<title></title>
<meta name="generator" content="LibreOffice 7.5.3.2 (MacOSX)">
<style type="text/css">
@page { size: 8.5in 11in; margin: 0.79in }
p { line-height: 115%; margin-bottom: 0.1in; background: transparent }
</style>
<p style="line-height: 100%; margin-bottom: 0in">
With DarwinKit you can create full Mac OS applications. There is
no need to use code to create the user interface. You can use
nib files and Xcode to create them. This tutorial
will take you step by step thru the application creation
process.<br>
</p>
<p style="line-height: 100%; margin-bottom: 0in"><font size="+1"><u>Directions:</u></font><br>
</p>
</p>
<ol>
<li>Start Xcode.</li>
<li>Create a new empty XIB file by going to File -> New ->
macOS-> User Interface -> Empty.<br>
<br>
<br>
</li>
<li>Push the Next button and save the file as MainMenu.xib.</li>
<li>Show the library by going to View->Show Library.<br>
<br>
<br>
</li>
<li>In the search field at the top enter "window".</li>
<li>A window appears in the search results.</li>
<li>Drag this window object to the middle of the screen while
holding down the Option key.<br>
Note: Holding down the Option key initially makes the Library
window stay open for subsequent drags.</li>
<li>Next search for a push button.</li>
<li>Drag this control to the window.</li>
<li>Then find a textfield and drag it onto the window.<br>
<br>
<br>
</li>
<li>You may close the Library window now if you wish.</li>
<li>Click on the textfield to select it. <br>
</li>
<li>Click on this button to show the Attributes Inspector.<br>
<br>
<br>
</li>
<li>In the Attributes window scroll down to the View section.</li>
<li>In the Tag field enter 1.<br>
<br>
<br>
</li>
<li>Do the same thing for the push button except enter 2 this
time.
<meta http-equiv="content-type" content="text/html;
charset=UTF-8">
</li>
<li>
<title></title>
<meta name="generator" content="LibreOffice 7.5.3.2 (MacOSX)">
<style type="text/css">
@page { size: 8.5in 11in; margin: 0.79in }
p { line-height: 115%; margin-bottom: 0.1in; background: transparent</style>Click
on the window's title bar.<br>
<br>
<style type="text/css"></style>
</li>
<li>
<p style="line-height: 100%; margin-bottom: 0in">In the
Attributes
window under the Window selection enter "My Go Application"
in the Title section. This will set the window's title to "My
Go
Application".<br>
<br>
</p>
</li>
<li>
<title></title>
<meta name="generator" content="LibreOffice 7.5.3.2 (MacOSX)">
<style type="text/css">
@page { size: 8.5in 11in; margin: 0.79in }
p { line-height: 115%; margin-bottom: 0.1in; background: transparent }
</style>
<p style="line-height: 100%; margin-bottom: 0in">
Click on the button.</p>
</li>
<li>In the Attributes
window in the Title field set the button's title to "Push".<br>
How the application should look:<br>
<br>
</li>
<li>Create a new empty file called main.go.</li>
<li>Save this file in the same folder as the xib file. </li>
<li>Copy and paste this code into the file:<br>
<br>
// File: main.go<br>
// Description: Uses a NIB file to display the interface<br>
// Run directions: go run main.go<br>
<br>
package main<br>
<br>
import (<br>
    "fmt"<br>
    "os"<br>
    "github.com/progrium/macdriver/macos/appkit"<br>
    f
"github.com/progrium/macdriver/macos/foundation"<br>
    "github.com/progrium/macdriver/objc"<br>
    "github.com/progrium/macdriver/helper/action"<br>
    "unsafe"<br>
)<br>
<br>
// used by both main() and doButton()<br>
var textField appkit.TextField<br>
<br>
func main() {<br>
    // setup the application<br>
    app := appkit.Application_SharedApplication()<br>
   
app.SetActivationPolicy(appkit.ApplicationActivationPolicyRegular)<br>
    app.ActivateIgnoringOtherApps(true)<br>
        <br>
    // get the nib file's data<br>
    godata, err := os.ReadFile("MainMenu.nib")<br>
    handleError(err != nil, "Failed to load nib
file")<br>
    myNib :=
appkit.NewNibWithNibDataBundle(godata, nil)<br>
    <br>
    // obtain all root level objects from the nib
file<br>
    var myObjects = f.Array_Array()<br>
    status :=
myNib.InstantiateWithOwnerTopLevelObjects(nil,
unsafe.Pointer(&myObjects))<br>
    handleError(status == false, "Failed to
instantiate nib file")<br>
<br>
    // find the window and display it<br>
    // assumes there is only one window object at
the root level<br>
    var i uint<br>
    var mainWindow appkit.Window<br>
    for i = 0; i < myObjects.Count(); i++ {<br>
        theObject :=
myObjects.ObjectAtIndex(i)<br>
        if
theObject.IsKindOfClass(objc.GetClass("NSWindow")) {<br>
           
mainWindow = appkit.WindowFrom(theObject.Ptr())<br>
           
mainWindow.OrderFront(nil)<br>
            break<br>
        }<br>
    }<br>
<br>
    // if the window was not found<br>
    handleError(mainWindow.IsNil(), "Failed to
find the window object")<br>
<br>
    // setup the button<br>
    aButton :=
mainWindow.ContentView().ViewWithTag(1)<br>
    handleError(aButton.IsNil(), "Failed to find
the button object")<br>
    action.Set(appkit.ButtonFrom(aButton.Ptr()),
doButton)<br>
<br>
    // setup the textfield<br>
    textFieldView :=
mainWindow.ContentView().ViewWithTag(2)<br>
    handleError(textFieldView.IsNil(), "Failed to
find the textfield object")<br>
    textField =
appkit.TextFieldFrom(textFieldView.Ptr())<br>
<br>
    // start the main loop<br>
    app.Run()<br>
}<br>
<br>
// handles any error situations<br>
func handleError(isProblem bool, errorMessage string) {<br>
    if isProblem == true {<br>
        panic(errorMessage)<br>
    }<br>
}<br>
<br>
// called when the user pushes the button<br>
func doButton(sender objc.Object) {<br>
    fmt.Println("button pushed")<br>
    textField.SetStringValue("You pushed the
button")<br>
}<br>
<br>
<br>
</li>
<li>Open the Terminal application.</li>
<li>cd to the folder that contains all the project files.<br>
</li>
<li>Run this command to setup the program:<br>
go mod init program</li>
<li>Then open the file go.mod and add these lines to the end of
the file:<br>
require github.com/progrium/macdriver v0.5.0  <br>
replace github.com/progrium/macdriver => <path to your
darwinkit folder>  <br>
</li>
<li>Fill in the path of your local repo in the last line. Be sure
there is at least one space between the '=>' and the start of
your path.</li>
<li>Convert the MainMenu.xib file to a nib file using this
command:<br>
ibtool --compile MainMenu.nib MainMenu.xib</li>
<li>Now you will run this program using this command:<br>
go run main.go</li>
</ol>
Congratulations! You have finished making your application.<br>
<br>
<br>
<br>
<u><br>
Issues<br>
<br>
</u>If you see this error while using the ibtool:<br>
<u></u>xcode-select: error: tool 'ibtool' requires Xcode, but active
developer directory '/Library/Developer/CommandLineTools' is a
command line tools instance<br>
<br>
Run this command to fix this problem:<br>
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer<br>
<br>
<br>
<u></u>
<p><u>How the Program Works</u></p>
<p>The root level of the nib file contains four items, File's Owner,
First Responder, Application, and the window we created. The Nib
method InstantiateWithOwnerTopLevelObjects() is used to get all
the root level objects and place them into an array. The loop in
the main() function is used to look thru each object in the array.
If it finds an object that is of type NSWindow then we have found
the window we created. <br>
</p>
<p>The button and the textfield are looked up by tag number, bound
to local variables, and then setup for use.<br>
</p>
<p>
</p>
<title></title>
<meta name="generator" content="LibreOffice 7.5.3.2 (MacOSX)">
<style type="text/css">
@page { size: 8.5in 11in; margin: 0.79in }
p { line-height: 115%; margin-bottom: 0.1in; background: transparent }
</style>
</body>
</html>
