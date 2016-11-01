## This description is baed on code in Module-12 repository

On Module-11, our CompanyConfig.java file looks like:

@Component
@ComponentScan("com.branch.springwork")
public class CompanyConfig {

}


Where we have not defined beans in this step.

Now we are going to define beans with java Code. (NO XML)

## Development Steps:

### 1. Define method to expose bean.

@Configuration
	public class CompanyConfig {

	// define bean for MyEmployeeService
	@Bean
	public EmployeeService myEmployeeService() {
		return new MyEmployeeService();
	}

### 2. Inject bean dependencies

	// define bean for our Engineering Team AND inject dependency
	@Bean
	public Manager engineeringTeam() {
		return new EngineeringTeam(myEmployeeService());
	}

### 3. Read spring java configuration class

	//load the spring configuration file
	AnnotationConfigApplicationContext context =  new	
			AnnotationConfigApplicationContext(CompanyConfig.class);

### 4. Retrieve bean from spring container

	//retrieve bean from spring container
	Manager manager = context.getBean("engineeringTeam", Manager.class);
           	