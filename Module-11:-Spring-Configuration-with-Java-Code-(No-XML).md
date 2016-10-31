## This description is based on code provided in module-11

So far we have seen there are two ways to configure spring container:

**1. Full XML**
**2. XML Component Scan**

### In this example, we will see third one which is:

**3. Java Code: NO XML**

## Development Steps:

### 1. Create a Java class and annotate as @Configuration
	@Component
	public class AccountConfig {
	}

### 2. Add component scanning support:@ComponentScan(optional) 
	@Component
	@ComponentScan("com.branch.springwork")
	public class AccountConfig {
	}
### 3. Read Spring Java configuration class 
	AnnotationConfigApplicationContext context =  new
                             AnnotationConfigApplicationContext(AccountConfig.class);
									    
### 4. Retrieve bean from Spring container 
	Manager manager = context.getBean("engineeringTeam", Manager.class); 



