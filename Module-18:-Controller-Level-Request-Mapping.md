## Complete running code is available in Module-18

The @RequestMapping annotation is used at controller class which controls the incoming request at level and then map with the methods. This way is useful to filter the incoming request at very top level.

### ScholarshipController.jsp

@Controller
@RequestMapping("/scholarship")
public class ScholarshipController {
	
	// need a controller method to show the initial HTML form
	@RequestMapping(“/showForm")  ==> maps to /scholarship/showForm
	public String showForm() {
		return "scholarship-application-form";
	}
	
	// need a controller method to process the HTML form
	@RequestMapping(“/processForm") ==> maps to /scholarship/processForm
	public String processForm() {
		return "scholarship";
	}

 . . . . .
 . . ….

}

### ApplicationController.jsp

@Controller
@RequestMapping("/admission")
public class ApplicationController {
	
	// need a controller method to show the initial HTML form
	@RequestMapping(“/showForm")  ==> maps to /admission/showForm
	public String showForm() {
		return "application-form";
	}
	
	// need a controller method to process the HTML form
	@RequestMapping(“/processForm")  ==> maps to /admission/processForm
	public String processForm() {
		return "application";
	}
. . . . . .
. . . . . .
}
### In main-menu.jsp (Client)

`<!DOCTYPE html>`

`<html>`

`<body>`

`<h2>Spring MVC Demo - Home Page</h2>`

`<hr>`

`<a href="admission/showForm">Application Form</a>`

`<br><br>`

`<a href="sholarship/showForm">Scholarship Form</a>`

`</body>`

`</html>`

1. When user choose admission then it maps to AdmissionController with method showForm.
/admission/showForm

2. When user choose scholarship then it maps to ScholarshipController with method showForm.
/scholarship/showForm


### References:
1. Stacktips: http://stacktips.com/tutorials/java/spring/how-spring-controller-request-mapping-works-in-spring-mvc
2. luv2code: http://luv2code.com
