# messenger

A project that demonstrates adding a new project to the workspace, along with some more advanced Go concepts.

## Adding A New Project

The steps here are what I did to add this project to the workspace.  Obviously, this would not be needed again, as this is now in the workspace - but by adjusting the steps accordingly, new projects can follow the same pattern.

### Create directory for the project

We want a directory in the root directory of the project - it has to have the same name as the module:
```bash
mkdir messenger
```

### Initialize the module

```bash
cd messenger
go mod init maccergit/go-workspace/messenger
```

### Register the module with the workspace

```bash
cd ..
go work use ./messenger
```

## The Application

This will be a broadcast application that sends a message to a list of receivers.  In this simple application, the receivers will be either SMTP email or SMS phone message receivers, and we will start by mocking both types of receivers.  Thus, we will be able to see polymorphism as implemented in Go, by using code written against a common interface that has a different implementation for each implementor of the interface.

### The package

Since this will be an application, and not a library, the package must be "main".  For this simple application, we will put all the file in the same directory - and Go requires all files in the same directory to be in the same package, so we will start with all the files in the same "main" package.

### The interface

All the implementations will satisfy this interface.  In Go, interfaces can only contain method signatures (private ones are only visible in the same package).  Go supports "compile time duck typing" - when a variable is defined to be the interface type, and is then loaded with struct data, the compiler checks to see if the struct type satisfies the interface - and throws an error if it does not.

```go
// messenger/notifier.go
package main

// Notifier defines the "Contract" for any messaging service.
type Notifier interface {
	Send(message string) error
}
```

### Mock implementations

We start with mocks of the SMTP and SMS receiver types.  They will implement the interface - not that there is no obvious, direct link to the interface above (unlike the "implements" keyword in Java) - they tied to the interface simply by implementing it.  However, unlike dynamic languages (like Python or JavaScript), this is verified at compile time and not at run time.

Since it's possible for an implementation to fail to implement the desired interface (by accident), a neat trick is to include a throw away line of code that stores an instance of the struct as the desired interface - if there is a problem, the compiler will catch it in the implementation code, rather than later in the main code.  This also help declare the intent to implement a particular interface.  For efficiency purposes, we use "nil" (the empty pointer), cast it to be the correct pointer type, and then put it into a Notifier variable - since the variable name is "_", Go knows we intend to throw the variable away.

C/C++ programmers are probably confused here - it looks like we are putting a pointer type into a non-pointer variable.  However, Go interfaces are smart - they are actually structs that contain a pointer to the implementation code, and a pointer to the data.  When passed a pointer, they know to copy the pointer data - and when passed a value, Go copies the data to a temporary area, and then uses the pointers to that temporary area.

```go
// messenger/mocks.go
package main

import "fmt"

// These lines ensure at compile-time that our mocks satisfy the Notifier interface.
// If the interface changes, these lines will cause a compiler error here.
var _ Notifier = (*MockEmail) (nil)
var _ Notifier = (*MockSMS) (nil)

type MockEmail struct {
	Address string
}

func (m MockEmail) Send(msg string) error {
	fmt.Printf("[MOCK EMAIL] To: %s | Message: %s\n", m.Address, msg)
	return nil
}

type MockSMS struct {
	Number string
}

func (m MockSMS) Send(msg string) error {
	fmt.Printf("[MOCK SMS] To: %s | Message: %s\n", m.Number, msg)
	return nil
}
```

### The main program

The first pass of the main program pulls the message from the command line.  In a simple case like this (a single argument), we just try to pull it from "os.Args" - an exported variable.  Since there is no function call or error code, we do simple parsing with a plain old "if" condition.  The next project will show a slightly more sophisticated parser in a modified version of this project.

This first pass then sets up a slice (aka "list") of mock objects  Note that we declare the slice to contain the Notifier type - this prevents the rest of the code from having access to the implementation details (coding against the interface, and not against the concrete class).  We also initialize the objects using named initialization - positional initialization is also allowed, but using names future proofs the code.

The loop then loops over the implementations - but here, we are forced to code against the interface, and use polymorphism to determine what implementation function will get called.  This is fantastic, because when we add more implementations later on, we don't need to change this loop at all to handle the new implementations.

```go
// messenger/main.go
package main

import (
	"fmt"
	"os"
)

func main() {
	// If no argument is provided, we use a sensible default.
	message := "Default Broadcast: Hello from the Go Workspace!"
	if len(os.Args) > 1 {
		message = os.Args[1]
	}

	recipients := []Notifier {
		MockEmail {Address: "boss@example.com"},
		MockEmail {Address: "hr@example.com"},
		MockSMS {Number: "555-0101"},
		MockSMS {Number: "555-0999"},
	}

	fmt.Printf("--- Broadcasting: %s ---\n", message)

	for _, recipent := range recipients {
		if err := recipent.Send(message); err != nil {
			fmt.Printf("Error sending message: %v\n", err)
		}
	}

	fmt.Println("--- Broadcast Complete ---")
}
```

### Running the application

Go includes its own toolchain, so that compiling, linking, running, etc... are much easier.  When in the project directory, do the following to compile and run the code:
```bash
go run .
```
The code should compile and execute, showing the default message (since we did not pass an argument on the command line).  If you run it again, it should be a bit faster, as Go caches the build artifacts and compares them against the source - if the source has not changed, it uses the cached version.  It then runs a temporary executable so you can test the code.  Note that `go run main.go` would not work, as it would only compile the main code - using "." tells Go to compile all the files in the package.

To build an executable file, use:
```bash
go build .
```
and there will be an executable file left in the directory.  Note that this is "fat binary", linked with all the support routines - it's larger than many people expect, but is completely standalone and does not require any external support libraries.

### Stub the actual implementation classes

The next step is to add the actual implementation classes that will actually send email or SMS messages.  However, as a small step, this will start as stub classes that display a different message.  And since the SMS will be implemented as an email-to-SMS gateway, it can be viewed as having much of the same functionality, with additions.  While Go does not support inheritance, it does have built in support for composition.  When a struct is embedded into another struct, its interface is promoted (not nested), so the resulting interface is the union of the composed interfaces.

```go
// messenger/actual.go
package main

import "fmt"

var _ Notifier = (*ActualEmail)(nil)
var _ Notifier = (*Email2SMS)(nil)

type ActualEmail struct {
	SMTPServer string
}

func (e ActualEmail) Send(msg string) error {
	fmt.Printf("[REAL EMAIL] Sending via %s: %s\n", e.SMTPServer, msg)
	return nil
}

type Email2SMS struct {
	ActualEmail // no field name, just type - signatures are promoted
	Gateway     string
}
```

We can then add these new Notifiers to the list in the main code:

```go
	recipients := []Notifier{
		MockEmail{Address: "boss@example.com"},
		MockEmail{Address: "hr@example.com"},
		MockSMS{Number: "555-0101"},
		MockSMS{Number: "555-0999"},
		ActualEmail{SMTPServer: "smtp.gmail.com"},
		Email2SMS{
			ActualEmail: ActualEmail{SMTPServer: "smtp.provider.com"},
			Gateway:     "vtext.com",
		},
	}
```

which then produces output for all the different Notifiers in the list:

```
go run .
--- Broadcasting: Default Broadcast: Hello from the Go Workspace! ---
[MOCK EMAIL] To: boss@example.com | Message: Default Broadcast: Hello from the Go Workspace!
[MOCK EMAIL] To: hr@example.com | Message: Default Broadcast: Hello from the Go Workspace!
[MOCK SMS] To: 555-0101 | Message: Default Broadcast: Hello from the Go Workspace!
[MOCK SMS] To: 555-0999 | Message: Default Broadcast: Hello from the Go Workspace!
[REAL EMAIL] Sending via smtp.gmail.com: Default Broadcast: Hello from the Go Workspace!
[REAL EMAIL] Sending via smtp.provider.com: Default Broadcast: Hello from the Go Workspace!
--- Broadcast Complete ---
```

### SMTP basics

In order to actually send data over the network, we need an SMTP relay that can accept an SMTP connection, accept the email over the connection, and (theoretically) forward the email to the receiver - the SMTP server effectively acts like the post office for email.  However, most SMTP servers have security measures in place to prevent email spoofing - the will usually only accept email requests from registered users that they know - so when an email comes from "gmail.com", you know it really came from that domain and was not relayed from another domain.  Likewise, many also have authentication requirements to verify the user.  This can be a pain for testing - but there are a couple solutions (one delivers the complete email experience, the other is a good simulation):

#### Gmail

> By [signing up for a free gmail account](https://accounts.google.com/signup), a user can send emails from their account, and gmail will relay those emails.  There are some hoops to jump through to make this work, as gmail wants to be sure the account is being used by the authorized user.  Signing up for gmail requires coming up with an account name and providing a password - but Google (who runs gmail) likes users to have 2-factor authentication, and programs don't really play well with that.  However, on the Google account page, a search for "App" will usually show "Application Password" as an option - you will provide the name of the application (use something descriptive like "Messenger Go Project"), at which point the "Create" button will be available - create a 16 character password (the spaces are just to make it easier to read - don't include the spaces) that you should save (if you lose it, you will need to create a new one).

#### [ethereal.email](https://ethereal.email)

> This is an SMTP email simulation - you can send emails to it as if it were an SMTP relay, but the emails are never sent to their destination.  Instead, they are stored for a few hours (so you can view the results) and then deleted.  It's a free service - you need to ask for an account (you don't provide any information), and it will generate a username and password for you to use to authenticate when sending email (it's also what you use to view the saved results).

While plain SMTP uses no encryption on port 25, this tends not to work for testing due to extra security added by email servers.  Instead, authenticated SMTP over SSL on port 587 is used.  Once you have an account on an SMTP end point, it can be tested by using the "curl" command line utility:

```bash
curl --url 'smtp://smtp.gmail.com:587' \
  --ssl-reqd \
  --user 'your_gmail@gmail.com:your_16char_password' \
  --mail-from 'your_gmail@gmail.com' \
  --mail-rcpt 'your_gmail@gmail.com' \
  --upload-file - <<EOF
From: your_gmail@gmail.com
To: your_gmail@gmail.com
Subject: Real Notification
This is a real email from the command line.
EOF
```

```bash
curl --url 'smtp://smtp.ethereal.email:587' \
  --ssl-reqd \
  --user 'your_ethereal_user:your_ethereal_pass' \
  --mail-from 'test@example.com' \
  --mail-rcpt 'test@example.com' \
  --upload-file - <<EOF
From: test@example.com
To: test@example.com
Subject: Ethereal Test
This is a fake email for testing!
EOF
```

In this case, we are sending from out gmail account back to our gmail account - it will be very fast!  The address in each line is important - the one with the password is used for server authentication, the next two lines are used by the server to determine where the mail is from and where it should be delivered, and the ones in the body are parsed by the mail reader (the reader never gets the other metadata).  Note that if you try to use a non-gmail address in your "--mail-from" with the gmail server, it will probably reject the email (the recipient can be any address, and gmail will try to deliver it to that address).  Also, if the "--mail-from" (MTA header) and the "From:" (mail body) don't match, then the mail reader may flag the email as "phishing", "suspect", or "spam".  Note that ethereal.email does not care about any of these addresses - as long as the authorization is OK, it will consume the email.

### Email implementation

Now we are ready to implement the code to send emails.  The first thing to note is any SMTP override will probably need both the fully qualified account info (account name and server name - and often the account name is an email address) and a password.  Also, we need a Target email address.  Also, parsing the SMTP server string has lots of opportunities to throw an error - so let's put that in a helper method.  Once we have all the pieces, we can set up the mail data and then call a library routine to send the email.

### Environment Variables

We should never hard code user names or passwords where they might be visible.  While a best practice is to use certificates, a simple approach on a non-shared system is to use environment variables.  Here, we will use the following environment variables : 

| Environment Variable | Example&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
| :--- | :--- | :--- |
| SMTP_ACCOUNT | somename123@gmail.com@&#8203;smtp.gmail.com | Default post office - note the email address as the login, followed by the actual SMTP server - the funny format with two "@" characters is something we need to handle when we parse the string |
| SMTP_PASS | some_secret_password | The associated password - in this case, the 16-character password generated by Google |

Once these variables are set (with "export" - consider adding them to .bashrc to make them persist, or a config script), they can be used by the main program as defaults - or overridden by the Notifier object.  Also note that some email servers will allow for some slop - they may accept the SMTP server name without the "smtp." prefix - this is typically the root web server name, but access on port 587 may get routed to the correct SMTP server (or not - depending on how strict the server is configured).

This use of the environment variables can be done in the helper function that parses the SMTP server config.  This is currently defined as a helper function - but if it turns out its not something that will be used anywhere else, it could be refactored into a method on the ActualEmail type so that we don't need to pass in the values:

```go
package main

import (
	"fmt"
	"net/smtp"
	"os"
	"strings"
)

var _ Notifier = (*ActualEmail)(nil)
var _ Notifier = (*Email2SMS)(nil)

type ActualEmail struct {
	SmtpOverride string // format: user@host:port (or user@domain@host:port)
	SmtpPass     string // ignored unless SmtpOverride is used
	Target       string
}

func parseSmtpConfig(smtpConfig string, smtpPass string) (user string, hostConfig string, pass string, err error) {
	if smtpConfig == "" {
		smtpConfig = os.Getenv("SMTP_ACCOUNT")
		smtpPass = os.Getenv("SMTP_PASS")
	}

	if smtpConfig == "" {
		return "", "", "", fmt.Errorf("configuration error: no SMTP config found (struct or env)")
	}

	if smtpPass == "" {
		return "", "", "", fmt.Errorf("auth error: no SMTP password found for '%s'", smtpConfig)
	}

	lastAtIndex := strings.LastIndex(smtpConfig, "@")

	if lastAtIndex == -1 {
		return "", "", "", fmt.Errorf("invalid config format: %s (missing @)", smtpConfig)
	}

	return smtpConfig[:lastAtIndex], smtpConfig[lastAtIndex+1:], smtpPass, nil
}

// Send satisfies the Notifier interface
func (e ActualEmail) Send(msg string) error {
	user, host, pass, err := parseSmtpConfig(e.SmtpOverride, e.SmtpPass)
	if err != nil {
		return err
	}

	hostParts := strings.Split(host, ":")
	server := hostParts[0]
	port := "587"
	if len(hostParts) > 1 {
		port = hostParts[1]
	}

	auth := smtp.PlainAuth("", user, pass, server)
	addr := fmt.Sprintf("%s:%s", server, port)
	header := fmt.Sprintf("From: %s\r\nTo: %s\r\nSubject: Go Messenger Alert\r\n\r\n", user, e.Target)
	body := []byte(header + msg)

	if err := smtp.SendMail(addr, auth, user, []string{e.Target}, body); err != nil {
		return fmt.Errorf("delivery failed to %s: %w", e.Target, err)
	}

	fmt.Printf("[EMAIL] Successfully sent to %s\n", e.Target)
	return nil
}

type Email2SMS struct {
	ActualEmail // no field name, just type - signatures are promoted
	Gateway     string
}
```

And now we can update the main code to send emails to valid email addresses.  When we run it, we should see emails arrive at those addresses:

```go
package main

import (
	"fmt"
	"os"
)

func main() {
	// If no argument is provided, we use a sensible default.
	message := "Default Broadcast: Hello from the Go Workspace!"
	if len(os.Args) > 1 {
		message = os.Args[1]
	}

	recipients := []Notifier{
		MockEmail{Address: "boss@example.com"},
		MockEmail{Address: "hr@example.com"},
		MockSMS{Number: "555-0101"},
		MockSMS{Number: "555-0999"},
		ActualEmail{Target: "your_gmail_address@gmail.com"},
		ActualEmail{
			Target:       "example@example.com",
			SmtpOverride: "kendrick71@ethereal.email@smtp.ethereal.email",  // Use the email you got from ethereal.email
			SmtpPass:     "P8fFs2Xy2ChMfGJ8Zs",                             // Use the password you got from ethereal.email
		},
	}

	fmt.Printf("--- Broadcasting: %s ---\n", message)

	for _, recipent := range recipients {
		if err := recipent.Send(message); err != nil {
			fmt.Printf("Error sending message: %v\n", err)
		}
	}

	fmt.Println("--- Broadcast Complete ---")
}
```

To be clear - the ethereal.email test case tests the scenario where we are using ethereal.email as our sending post office - and not the destination post office.  Thus, we are asking ethereal.email to send the email to example@example.com, but instead of sending it to the fictitious address, the email is captured by ethereal.email where we can see it and make sure it is properly formatted.

### Remove SMS Notification

Originally, I had thought of adding an Email2SMS notifier - but it turns out that all the phone service providers have eliminated their free email-to-SMS bridges, and the remaining email-to-SMS bridges providers charge a fee for the service.  Rather than leaving this in as dead code, we'll pull it out (I'm leaving in the mock SMS - it's a fine example) - and we note that this means the "actual.go" is now entirely the ActualEmail implementation, so we should change the file name to "email.go".  To do this in a manner that keep git synchronized, we use ```git mv actual.go email.go``` - the file will be renamed in the file system, git will note the move and stage the change, and VS Code will also note the change.  Later, when we push the changes to the remote repo, the remote repo will then be in sync.

### HTTP Notification

Instead, we'll add HTTP notifications, and use testing sites to see the results.  Asking the AI about sites that can be used to test HTTP notifications turned up a couple that looked interesting:

#### [webhook.site](http://webhook.site)

Opening the site will automatically generate and present you with a unique URL that will be valid for seven days (after seven days, the URL is deleted - but you can generate new URLs as needed), and which will capture HTTPS requests sent to that URL - you can then view the details of those requests.  The site also generates a unique destination email address that can also be used for email testing.

Sending an HTTPS GET to the URL will result in a default page that says "you have not set up a default page" - you can configure the URL to return a custom page, send POST requests, and so on - and see the results of running those requests.  Since we are doing notifications, we are not expecting to get data back - so we will be sending POST requests:

```bash
curl -X POST \
     -d 'System Alert: The gophers are restless.' \
     https://webhook.site/bf0b1f13-807e-4fe6-9c9f-8e24c0673af6 # <----- replace this with the URL that was generated for you
```

#### [ntfy.sh](http://ntfy.sh)

With ntfy.sh, all you need to do is navigate to ```https://nfy.sh/TOPIC_NAME``` to create TOPIC_NAME "on the fly" - and then sending a POST to that same URL will result in that topic notifying anything that subscribes to that topic (such as any web browsers looking at that page).  There are also desktop and phone apps that can listen to a topic - these will also be notified of updates on that topic.  Note that there is no authentication or other way of preventing access to a topic - and the only way to keep other people from accidentally stepping on your topic is to pick a unique topic name.

Example:

1. Browse to ```https://ntfy.sh/this_is_an_ntfy_test``` - the window will show the topic (if desktop notifications are disabled, you might wish to enable them to get the full experience).  Leave the browser window open, and open a command line window.
2. In the command line, type:
    ```bash
    curl -d 'The Go build just finished!' ntfy.sh/this_is_an_ntfy_test
    ```
    and notice the notifications that pop up.

### HTTP Implementation

Since we only need an unauthenticated endpoint for using our test services, we can simply take a URL and the message for the notification.  Of course, a more sophisticated Notifier might need to authenticate and hold a token.  We then use a library call to send the POST message - the only tricky parts here are that the call wants an io.Reader instead of a string, and we need to be sure to close the result that comes back to make sure we don't leak memory.

```go
// messenger/web.go
package main

import (
	"fmt"
	"net/http"
	"strings"
)

// Ensure WebNotifier satisfies the Notifier interface
var _ Notifier = (*WebNotifier)(nil)

type WebNotifier struct {
	URL string
}

// This is what we need to satisfy the Notifier interface
func (w WebNotifier) Send(msg string) error {
	resp, err := http.Post(w.URL, "text/plain", strings.NewReader(msg))
	if err != nil {
		return fmt.Errorf("web request failed: %w", err)
	}

	defer resp.Body.Close()

	// In HTTP, a "success" is anything in the 200-299 range.
	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		return fmt.Errorf("server returned error status: %s", resp.Status)
	}

	fmt.Printf("[WEB] Successfully notified %s\n", w.URL)
	return nil
}
```

To get the io.Reader object required by the http.Post() call, we simply use strings.NewReader() to wrap the string in an io.Reader to satisfy the required interface.  To enforce closing the response, we use ```defer``` to ensure that no matter what path we take, we close the response before exiting the function - this is a fairly simple function, so we can do it in the same function.  Otherwise, we would refactor the code into a helper function or method to make sure the scope was easy to determine.

We then add our new Notifier type to the list of Notifiers in the main code - note that by programming against the common interface, we don't need to change anything else:

```go
package main

import (
	"fmt"
	"os"
)

func main() {
	// If no argument is provided, we use a sensible default.
	message := "Default Broadcast: Hello from the Go Workspace!"
	if len(os.Args) > 1 {
		message = os.Args[1]
	}

	recipients := []Notifier{
		MockEmail{Address: "boss@example.com"},
		MockEmail{Address: "hr@example.com"},
		MockSMS{Number: "555-0101"},
		MockSMS{Number: "555-0999"},
		ActualEmail{Target: "your_gmail@gmail.com"},
		ActualEmail{Target: "your.work@your_work.com"},
		ActualEmail{
			Target:       "example@example.com",
			SmtpOverride: "kendrick71@ethereal.email@smtp.ethereal.email",
			SmtpPass:     "P8fFs2Xy2ChMfGJ8Zs",
		},
		WebNotifier{URL: "https://webhook.site/bf0b1f13-807e-4fe6-9c9f-8e24c0673af6"},
		WebNotifier{URL: "https://ntfy.sh/johnmc_go_test_topic"},
	}

	fmt.Printf("--- Broadcasting: %s ---\n", message)

	for _, recipent := range recipients {
		if err := recipent.Send(message); err != nil {
			fmt.Printf("Error sending message: %v\n", err)
		}
	}

	fmt.Println("--- Broadcast Complete ---")
}
```

After running the code, not only do the emails get sent, but you should see a notification on the associated web pages (if the ntfy.sh page was up, or you had the associated app running, you should also have gotten a notification) - I noticed the webhook.sh page required a refresh to see the notification POST.

### Using A Config File

We probably should not have our recipients hard-coded into the program - we don't want to change the code every time our recipient list changes.  Since we are using polymorphism, we don't need the recipient types established at compile time - they can be determined at run time.

Imagine a config file that looks like this:

```
MockEmail|boss@example.com
MockEmail|hr@example.com
MockSMS|555-0101
MockSMS|555-0999
Email|your_gmail@gmail.com
Email|your.work@your_work.com
Email|example@example.com:SmtpOverride=kendrick71@ethereal.email@smtp.ethereal.email:SmtpPass=P8fFs2Xy2ChMfGJ8Zs
Web|https://webhook.site/bf0b1f13-807e-4fe6-9c9f-8e24c0673af6
Web|https://ntfy.sh/your_go_test_topic
```
