
## This description is based on code provided in module-8

In previous example code, we had one interface called EmployeeService.java which contains following method:

public String getMarketSaleStatus();

And this method is implemented in **MyEmployeService.java** class.

What about if we implement getMarketSaleStatus() method in more than one class?
In  this module, the implementation is done in following classes.

**RandomEmployeeService.java**
**SalesEmployeeService.java**

**Console output:**

Error creating bean with name 'engineeringTeam' defined in file [/Users/dinesh/Documents/myworkspace/spring-multiple-serviceImpl-m8/bin/com/branch/springwork/EngineeringTeam.class]: Unsatisfied dependency expressed through constructor parameter 0; nested exception is org.springframework.beans.factory.NoUniqueBeanDefinitionException: No qualifying bean of type [com.branch.springwork.EmployeeService] is defined: expected single matching bean but found 3: myEmployeeService,randomEmployeeService,salesEmployeeService
Caused by: org.springframework.beans.factory.NoUniqueBeanDefinitionException:

No qualifying bean of type [com.branch.springwork.EmployeeService] is defined: expected single matching bean but found 3: 
myEmployeeService, randomEmployeeService, salesEmployeeService


## This kind of exception is solved by using @Qualifying annotation.

In main function, retrieving bean from spring container for EngineeringTeam class.

//retrieve bean from spring container
Manager manager = context.getBean("engineeringTeam", Manager.class);


## Use of @Qualifying with field in EngineeringTeam class.

// Using @Qualifier with field
@Autowired
@Qualifier("randomEmployeeService")
private EmployeeService empService;


## What about the use of @Qualifier(“randomEmployeeService") with constructor?

This is little tricky. You can’t use same way as with field. Please see the below to use @Qualifier with constructor:

@Autowired

public EngineeringTeam(@Qualifier("salesEmployeeService") EmployeeService empService) {

	this.empService = empService;

}



