This description is based on code provided in module-15

The Spring’s approach to building a website is to submit a HTTP requests that are handled by the controller. The controller can be identified by @Controller annotation. 

The ApplicationController in below code using a controller method to show the initial HTML form.

@Controller
public class ApplicationController {
	
	// need a controller method to show the initial HTML form
	@RequestMapping("/showForm")
	public String showForm() {
		return "application-form";
	}
	
	// need a controller method to process the HTML form
	@RequestMapping("/processForm")
	public String processForm() {
		return "application";
	}

}

The mapping annotations allows us to use map HTTP requests to specific controller methods. Two methods in above controller code are mapped using @RequestMapping annotations which by default maps all HTTP operations, such as GET and POST.

### 1. /showForm ==> mapped to showForm() method ==>which returns “application-from”
### 2. /processForm ==> mapped to processForm() method ==>which returns “application”


## Application Form (/showForm)

### application-form.jsp:

`<!Doctype html>`

`<html>`

`<head>`

`<title>Application form</title>`

`</head>`

`<body>`

	<h2>Application Form:</h2>

     <form action="processForm" method="GET">

     <input type="text" name="personName" placeholder="Your full name please"/>

     <br><br>

     <input type="text" name="personAddress" placeholder="Your address please"/>

     <br><br>

     <input type="text" name="personEmail" placeholder="Your email Please"/>

     <br><br>

     <input type="text" name="personPhone" placeholder="Your phone number Please"/>

     <br><br>

     <input type="submit" />

     </form>

     <br><br>

     <p>We keep your data confidential.</p>

</body>

</html>

The HTML form then sends a GET request for /processForm by returning the name of the view (application in this example). The view is responsible for rendering the HTML content.

## view:

### application.jsp

`<html>`

`<head>`

`<title>Application form</title>`

`</head>`

`<body>`

`Thank you for submitting application form to us!`

`<br><br>`

`<h2>Your Details: </h2>`

`<br><br>`

`Name: ${param.personName}`

`<br><br>`

`Address: ${param.personAddress}`

`<br><br>`

`Email: ${param.personEmail}`

`<br><br>`

`Phone: ${param.personEmail}`
    
`</body>`

`</html>`

## Client Request ==> /showForm ==> /processForm ==> View (application.jsp)

References:
1. Handling Form Submission: https://spring.io/guides/gs/handling-form-submission/
2. luv2code.com: http://www.luv2code.com
