<html>
<head>
</head>
<body>
<p style="line-height: 100%; margin-bottom: 0in">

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
![ShowLibrary](https://github.com/programmingkidx/macdriver/assets/19289541/94af0d32-bbed-40fa-a79f-46a87aa05b8a)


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
</li>
<li>
Click on the window's title bar.<br>
<br>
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

	// File: main.go
	// Description: Uses a NIB file to display the interface
	// Run directions: go run main.go
	package main

	import (
		"fmt"
		"os"
		"github.com/progrium/macdriver/macos/appkit"
		f "github.com/progrium/macdriver/macos/foundation"
		"github.com/progrium/macdriver/objc"
		"github.com/progrium/macdriver/helper/action"
		"unsafe"
	)

	// used by both main() and doButton()
	var textField appkit.TextField

	func main() {
		// setup the application
		app := appkit.Application_SharedApplication()
		app.SetActivationPolicy(appkit.ApplicationActivationPolicyRegular)
		app.ActivateIgnoringOtherApps(true)

		// get the nib file's data
		godata, err := os.ReadFile("MainMenu.nib")
		handleError(err != nil, "Failed to load nib file")
		myNib := appkit.NewNibWithNibDataBundle(godata, nil)

		// obtain all root level objects from the nib file
		var myObjects = f.Array_Array()
		status := myNib.InstantiateWithOwnerTopLevelObjects(nil, unsafe.Pointer(&myObjects))
		handleError(status == false, "Failed to instantiate nib file")

		// find the window and display it
		// assumes there is only one window object at the root level
		var i uint
		var mainWindow appkit.Window
		for i = 0; i < myObjects.Count(); i++ {
			theObject := myObjects.ObjectAtIndex(i)
			if theObject.IsKindOfClass(objc.GetClass("NSWindow")) {
				mainWindow = appkit.WindowFrom(theObject.Ptr())
				mainWindow.OrderFront(nil)
				break
			}
		}

		// if the window was not found
		handleError(mainWindow.IsNil(), "Failed to find the window object")

		// setup the button
		aButton := mainWindow.ContentView().ViewWithTag(1)
		handleError(aButton.IsNil(), "Failed to find the button object")
		action.Set(appkit.ButtonFrom(aButton.Ptr()), doButton)

		// setup the textfield
		textFieldView := mainWindow.ContentView().ViewWithTag(2)
		handleError(textFieldView.IsNil(), "Failed to find the textfield object")
		textField = appkit.TextFieldFrom(textFieldView.Ptr())

		// start the main loop
		app.Run()
	}

	// handles any error situations
	func handleError(isProblem bool, errorMessage string) {
		if isProblem == true {
			panic(errorMessage)
		}
	}

	// called when the user pushes the button
	func doButton(sender objc.Object) {
		fmt.Println("button pushed")
		textField.SetStringValue("You pushed the button")
	}


</li>
<li>Open the Terminal application.</li>
<li>cd to the folder that contains all the project files.<br>
</li>
<li>Run this command to setup the program:<br>
<pre>go mod init program</pre>
</li>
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
<br><br>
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

<u>
<br>
Issues<br>
<br>
</u>If you see this error while using the ibtool:<br>
<u></u>xcode-select: error: tool 'ibtool' requires Xcode, but active
developer directory '/Library/Developer/CommandLineTools' is a
command line tools instance<br>
<br>
Run this command to fix this problem:<br>
<pre>sudo xcode-select -s /Applications/Xcode.app/Contents/Developer</pre><br>
<br>
</body>
</html>
