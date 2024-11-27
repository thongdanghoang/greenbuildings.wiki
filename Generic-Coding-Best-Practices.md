# Introduction

Best practices are broken down in various categories:

- General programming
- Exception handling
- Resources management
- Design
- Transaction management
- Performance
- Security

## **Purpose**

Coding best practices are practices that, when understood and applied, ensure:

- Reduction of code defects (of various kinds and severity levels) by showing common coding traps and mistakes and ways to avoid them
- Increase of code readability and maintainability by providing a common and consistent way to code across team members and even across projects.

Understanding and applying these coding best practices will help every engineer become a better programmer.

## **Sources of coding best practices**

The content of this document is mainly sourced from results of recurrent defects analysis performed by Code Inspection teams. This is the main source for adding new Best Practices to this document.
Another source is contractor feedback on code created by engineers.
Finally, comments, provided by engineers themselves, based on their effective experience in projects, also help ameliorate this document by improving existing Best Practices.

## **How to use the document**

### **Reading for the first time**

If you are a newcomer, you have to read this document during the first month trial. There are many best practices in the document to read; hence you are advised to read three best practices every day. Thus, you can cover all practices by the end of the first month. Best Practices are not supposed to be learned “by heart”.

### **Use as a reference**

When you already have read this document, you can refer to it at any time during coding when you face a problem which you remember is addressed in one Best Practice (you can quickly look up best practices in the Table of Contents).

# General programming

**BP201: Prefer for-each to traditional loops**

**Problem: Traditional loops are error-prone for iterating over collections**

**Type: Reliability**

**Severity: Serious**

- **Bad code / behavior**
    
    ```java
    public Region findRegionByLocation(String locationName) {
        for (int i = 0; i < regionalData.getAllRegions().size(); i++) {
            Region region = regionalData.getAllRegions().get(i);
            Iterator<Country> countryIt = region.getCountries().iterator();
            while (countryIt.hasNext()) {
                Country country = countryIt.next();
                Iterator<Location> locationIt = country.getLocations().iterator();
                while (locationIt.hasNext()) {
                    Location location = locationIt.next();
                    if (StringUtils.equals(locationName, location.getLocationName())) {
                        return region;
                    }
                }
            }
        }
        return null;
    }
    ```
    

**Description:** Once being used in traditional loops, the iterator and index variable occur many times in each loop, which resulting in chances to get them wrong. The for-each loop gets rid of the opportunity for error by hiding the iterator or index variable completely. Its advantages over the traditional become greater when there are nested iterations over multiple collections.

- **Good code / behavior:**
    
    ```java
    **public Region findRegionByLocation(String locationName) {
        for (Region region : regionalData.getAllRegions()) {
            for (Country country : region.getCountries()) {
                for (Location location : country.getLocations()) {
                    if (StringUtils.equals(locationName, location.getLocationName())) {
                        return region;
                    }
                }
            }
        }
        return null;
    }**
    ```
    

**BP202: Do not use Assert at all in the code except for unit tests**

**Problem: Assert is not designed for business checking**

**Type: Reliability**

**Severity: Serious**

- **Bad code / behavior:**
    
    ```java
    @Override
    public Employee save(Employee employee) {
        if (employee.isNew()) {
            Department department = employee.getDepartment();
            assert (employeeDao.countByName(employee.getFirstName()) > 0);
            assert (departmentDao.countEmployee(department.getDepartmentId()) > department.getMaxEmployee());
        }
        return employeeDao.saveOrUpdate(employee);
    }
    ```
    
- **Description:**
    
    Assert should not be used in place of business checking because of the following reasons:
    
    - it is means for programming error check and not for business code
    - it can be turned off and cause the validation to fail
    - it cannot throw specific Exception
- **Good code / behavior:**
    
    ```java
    @Override
    public Employee save(Employee employee) throws EmployeeNameExistedException, DepartmentFullException {
        if (employee.isNew()) {
            if (employeeDao.countByName(employee.getFirstName()) > 0) {
                throw new EmployeeNameExistedException("Employee name existed", employee.getFirstName());
            }
     
            Department department = employee.getDepartment();
            if (departmentDao.countEmployee(department.getDepartmentId()) > department.getMaxEmployee()) {
                throw new DepartmentFullException("Department is full", department.getDepartmentName(),
                        department.getMaxEmployee());
            }
        }
        return employeeDao.saveOrUpdate(employee);
    }
    ```
    
- **Comment:**
    
    This is true for public methods, but for private, you can still use assertions (because that would be programming errors here)
    Whenever consider to use the Assertions we should think to provided utilities like Spring’s Assertion or Apache’s Validate or Guava’s Preconditions.
    
    ```java
    Spring’s Assertion.
    Assert.notNull(clazz, "The class must not be null");
    Assert.isTrue(i > 0, "The value must be greater than zero");
     
    Guava’s Preconditions
    Preconditions.checkArgument(input != null, "Input must be not null!");
     
    Apache’s Validate
    Validate.notNull(clazz, "The class must not be null");
    Validate.isTrue(i > 0, "The value must be greater than zero");
    ```
    

**BP203: Be careful of “TODO” leftovers in code**

**Problem: Nobody knows what “to do” with TODO comments left in code**

**Type: Maintainability**

**Severity: Serious**

- **Bad code / behavior:**
    
    ```java
    @Override
    public Employee save(Employee employee) throws EmployeeNameExistedException, DepartmentFullException {
        // TODO: rework the check later on.
        if (employee.isNew()) {
            if (employeeDao.countByName(employee.getFirstName()) > 0) {
                throw new EmployeeNameExistedException("Employee name existed", employee.getFirstName());
            }
     
            Department department = employee.getDepartment();
            if (departmentDao.countEmployee(department.getDepartmentId()) > department.getMaxEmployee()) {
                throw new DepartmentFullException("Department is full", department.getDepartmentName(),
                        department.getMaxEmployee());
            }
        }
        return employeeDao.saveOrUpdate(employee);
    }
     
    @Override
    public Employee delete(Employee employee) {
        // TODO Auto-generated method stub
        return null;
    }
    ```
    
- **Description:**
    
    Many times, developers keep auto-generated TODO comments in their code even though they have filled in the matching code block adequately.
    Also, sometimes, developers add some TODO comments just to remember that they should review some code part later on; however, very often, those TODO comments are never performed by the author and are kept for a long time. Later on, when they are discovered, nobody remembers what to do because those comments are not clear enough about the task to be performed and the necessary conditions to perform that task.
    
- **Good code / behavior:**
    
    Every **TODO** comment should clearly specify the following information:
    
    - **Who**: the visa of the author of this TODO comment (and probably the one who will have to perform this task later on)
    - **When**: the latest date (or milestone) at which this task should be performed in the code; this must also include conditions (if any) for this task to be start-able (e.g. external constraint, library version change…)
    - **Why**: the reason why we plan a change in the code and it can’t be done right now; this can help, later on, figuring out how important this task is for the project.
    - **What**: a good (detailed) description of the task that must be performed (so that it can be performed by someone else than the comment’s author if needed). This could include important advice (or warning) if there is some risk changing that code.
    
    ```java
    @Override
    public Employee save(Employee employee) throws EmployeeNameExistedException, DepartmentFullException {
        // TODO [JPO/IT2]: add validation to ensure that the employee
        // has correct commission value. Confirmation from CH is required.
        if (employee.isNew()) {
            if (employeeDao.countByName(employee.getFirstName()) > 0) {
                throw new EmployeeNameExistedException("Employee name existed", employee.getFirstName());
            }
     
            Department department = employee.getDepartment();
            if (departmentDao.countEmployee(department.getDepartmentId()) > department.getMaxEmployee()) {
                throw new DepartmentFullException("Department is full", department.getDepartmentName(),
                        department.getMaxEmployee());
            }
        }
        return employeeDao.saveOrUpdate(employee);
    }
     
    @Override
    public Employee delete(Employee employee) {
        // TODO [JPO/IT3]: implements this service when the Abacus webservice is
        // ready.
        return null;
    }
    ```
    

**BP204: Comparing two objects (“.equals” instead of “==”)**

**Problem:** Operator “**==**” actually compares the two object references and may result in wrong behavior

**Type: Functionality**

**Severity: Serious**

- **Bad code / behavior:**
    
    ```java
    public void removeEmployee(String visa) {
        Employee employeeToBeRemoved = null;
        for (Employee employee : employees) {
            if (employee.getVisa() == visa) {
                employeeToBeRemoved = employee;
                break;
            }
        }
        employees.remove(employeeToBeRemoved);
    }
    ```
    
- **Description:**
    
    When using operator “**==**”, the two involved object references are compared to see if they point to the same memory location.
    
    In Java, we cannot compare, for example, two instances of **`java.lang.String`** for equality with **`==`**. We must instead use the **`equals()`** method, which is inherited by all classes from **`java.lang.Object`**.
    
    In C#, the same principle hold, **`except`** for strings themselves, where `==` is equivalent to **`Equals`**.
    
- **Good code / behavior:**
    
    ```java
    public void removeEmployee(String visa) {
        Employee employeeToBeRemoved = null;
        for (Employee employee : employees) {
            if (employee.getVisa().equals(visa)) {
                employeeToBeRemoved = employee;
                break;
            }
        }
        employees.remove(employeeToBeRemoved);
    }
    ```
    

**BP205: Always invoke equals() on constants when comparing them with variables**

**Problem: NullPointerException may occur if equals() is invoked on variables when comparing them with constants**

**Type: Reliability**

**Severity: Non critical**

- **Bad code / behavior:**
    
    ```java
    private void initAction() {
        txtFirstName.addFocusListener(new FocusListener() {
             
            @Override
            public void focusLost(FocusEvent e) {
                if (!txtFirstName.getText().equals(Constants.EMPTY_STRING)) {
                    employeeModel.getData().setFirstName(txtFirstName.getText());
                }
            }
             
            @Override
            public void focusGained(FocusEvent e) {
                // Does nothing.
            }
        });
    }
    ```
    

**Description:  NullPointerException will occur in method initAction() above if txtFirstName.getText() returns null. Thus, it is a good practice to compare strings as shown below, that doesn’t result in an exception if the variable is indeed null.**

- **Good code / behavior:**
    
    ```java
    private void initAction() {
        txtFirstName.addFocusListener(new FocusListener() {
             
            @Override
            public void focusLost(FocusEvent e) {
                if (!Constants.EMPTY_STRING.equals(txtFirstName.getText())) {
                    employeeModel.getData().setFirstName(txtFirstName.getText());
                }
            }
             
            @Override
            public void focusGained(FocusEvent e) {
                // Does nothing.
            }
        });
    }
    ```
    

**BP206: Minimize the scope of local variables**

**Problem: Extending local variables’ scope reduces readability, maintainability and increase the likelihood of error**

**Type: Maintainability**

**Severity: Non critical**

**Bad code / behavior: N/A**

- **Description:**
    
    Declaring a local variable prematurely can cause its scope not only to extend too early, but also to end too late. The scope of a local variable extends from the point where it is declared to the end of the enclosing block. If a variable is declared outside of the block in which it is used, it remains visible after the program exits that block. If a variable is used accidentally before or after its region of intended use, the consequences can be disastrous.
    Thus, it is advised to declare the variable just before used. By minimizing the scope of local variables, you increase the readability and maintainability of your code and reduce the likelihood of error.
    

**Good code / behavior: N/A**

**BP207: Hard-coded value**

**Problem: Nobody understand meaning of a hard-coded value (especially for business value). When the same value is hard-coded on several places, it is the source of the code duplication and regression.**

**Type: Maintainability**

**Severity: Serious**

- **Bad code / behavior:**
    
    ```java
    public class UserValidator {
         
        public void validate(User user) {
            List<ValidationFieldError> fieldErrors = new ArrayList<>();
                 
            Pattern pattern = Pattern.compile("^[_A-Za-z0-9-\\+]+(\\.[_A-Za-z0-9-]+)*@"
                    + "[A-Za-z0-9-]+(\\.[A-Za-z0-9]+)*(\\.[A-Za-z]{2,})$");
                 
    if (StringUtils.isNotBlank(user.getEmail())
                    && !pattern.matcher(user.getEmail()).matches()) {
                addFieldError("userEmail", "validation.rule.email.invalid", fieldErrors);
            }
        }
    }
         
    public class CompanyValidator {
         
        public void validate(Company company) {
            List<ValidationFieldError> fieldErrors = new ArrayList<>();
                 
            Pattern pattern = Pattern.compile("^[_A-Za-z0-9-\\+]+(\\.[_A-Za-z0-9-]+)*@"
                    + "[A-Za-z0-9-]+(\\.[A-Za-z0-9]+)*(\\.[A-Za-z]{2,})$");
                 
            if (StringUtils.isNotBlank(company.getEmail())
                && !pattern.matcher(company.getEmail()).matches()) {
                addFieldError("companyEmail", "validation.rule.email.invalid", fieldErrors);
        }
        }
    }
    ```
    
- **Description:**
    
    Hard-coding a value inside application makes it hard for readers to understand its meaning and reduces software’s readability.
    Especially in case the value representing the same business or technical meaning is hard-coded on several places, it also becomes a source of code duplication and regression. Furthermore, whenever we want to update the value, it is very likely that we will forget to update some occurrences.
    The solution for this problem is to extract the hard-coded value into a meaningful constants and use this whenever we want to access the value at every place in the system.
    
- **Good code / behavior:**
    
    ```java
    public interface ValidationConstants {
             
        public static final String EMAIL_PATTERN = "^[_A-Za-z0-9-\\+]+(\\.[_A-Za-z0-9-]+)*@"
                + "[A-Za-z0-9-]+(\\.[A-Za-z0-9]+)*(\\.[A-Za-z]{2,})$";
         
        public static final String INVALID_MAIL_MSG_KEY = "validation.rule.email.invalid";     
    }
    public class UserValidator {
         
        public void validate(User user) {
            List<ValidationFieldError> fieldErrors = new ArrayList<>();
                 
            Pattern pattern = Pattern.compile(ValidationConstants.EMAIL_PATTERN);
                 
    if (StringUtils.isNotBlank(user.getEmail())
                    && !pattern.matcher(user.getEmail()).matches()) {
                addFieldError("userEmail", ValidationConstants.INVALID_MAIL_MSG_KEY, fieldErrors);
            }
        }
    }
         
    public class CompanyValidator {
         
        public void validate(Company company) {
            List<ValidationFieldError> fieldErrors = new ArrayList<>();
                 
            Pattern pattern = Pattern.compile(ValidationConstants.EMAIL_PATTERN);
                 
            if (StringUtils.isNotBlank(company.getEmail())
                && !pattern.matcher(company.getEmail()).matches()) {
                addFieldError("companyEmail", ValidationConstants.INVALID_MAIL_MSG_KEY, fieldErrors);
        }
        }
    }
    ```
    
- **Comment:**
    
    “Magic number” is also a subset of the “hardcoded value” issue, where we really don’t know what the meaning of the value is.
    
    **BAD CODE**
    
    ```java
    red = Math. min(red + 25, 255);
    ```
    
    **GOOD CODE**
    
    ```java
    final int ADDED_RED = 25;
    final int MAX_RED = 255;
             
    red = Math.min(red + ADDED_RED, MAX_RED);
    ```
    

# Exception handling

**BP301: Never leave empty catch block**

**Problem: Ignoring an exception will result in no way to trace back to the cause of the problem once it occurs**

**Type: Reliability**

**Severity: Critical**

- **Bad code / behavior:**
    
    ```java
    @Override
    public void exportToCSV(String filePath) {
        List<Employee> employees = employeeDao.getAll();
        StringBuilder content = new StringBuilder();
        for (Employee employee : employees) {
            content.append(employee.asCSVFormat());
            content.append(LINE_SEPARATOR);
        }
        FileWriter fw = null;
        try {
            fw = new FileWriter(new File(filePath));
            fw.write(content.toString());
            fw.flush();
        } catch (IOException e) {
             
        } finally {
            if (fw != null) {
                try {
                    fw.close();
                } catch (IOException e) {
     
                }
            }
        }
    }
    ```
    
- **Description:**
    
    Ignoring an exception is analogous to ignoring a fire-alarm and will result in:
    
    - an application silently continues in case of error
    - no easy way to trace back to original source of error
    In normal case (first case in the example above), it is advised to:
    - log the exception in “error” level to ensure that the exception is traced back in case client code forgets to do that
    - propagate the original, or respectively translate and then propagate the translated exception outward to help preserving information to aid in debugging the failure
    At the very least (second case in the example above), the catch block should contain a log of the exception to help investigating the matter if the exception happens more often.
- **Good code / behavior:**
    
    ```java
    @Override
    public void exportToCSV(String filePath) {
        List<Employee> employees = employeeDao.getAll();
        StringBuilder content = new StringBuilder();
        for (Employee employee : employees) {
            content.append(employee.asCSVFormat());
            content.append(LINE_SEPARATOR);
        }
        FileWriter fw = null;
        try {
            fw = new FileWriter(new File(filePath));
            fw.write(content.toString());
            fw.flush();
        } catch (IOException e) {
            LOGGER.error("Error occured when writing file", e);
            throw new RuntimeException("Error occured when writing file", e);
        } finally {
            if (fw != null) {
                try {
                    fw.close();
                } catch (IOException e) {
                    LOGGER.error("Error occured when closing file", e);
                }
            }
        }
    }
    ```
    

**BP302: Be specific when throwing exception**

**Problem:** It is difficult for client code to deal properly with “*generic*” exceptions

**Type: Reliability**

**Severity: Serious**

- **Bad code / behavior:**
    
    ```java
    @Override
    public Employee save(Employee employee) throws Exception {
        if (employee.isNew()) {
            if (employeeDao.countByName(employee.getFirstName()) > 0) {
                throw new Exception("Employee name existed: "
                        + employee.getFirstName());
            }
     
            Department department = employee.getDepartment();
            if (departmentDao.countEmployee(department.getDepartmentId()) > department
                    .getMaxEmployee()) {
                throw new Exception("Department is full: "
                        + department.getDepartmentName());
            }
        }
        return employeeDao.saveOrUpdate(employee);
    }
    ```
    

**Description: In above example, it is difficult for client code to figure out which specific error has occurred**

- **Good code / behavior:**
    
    ```java
    @Override
    public Employee save(Employee employee)
            throws EmployeeNameExistedException, DepartmentFullException {
        if (employee.isNew()) {
            if (employeeDao.countByName(employee.getFirstName()) > 0) {
                throw new EmployeeNameExistedException("Employee name existed: "
                        + employee.getFirstName());
            }
     
            Department department = employee.getDepartment();
            if (departmentDao.countEmployee(department.getDepartmentId()) > department
                    .getMaxEmployee()) {
                throw new DepartmentFullException("Department is full: "
                        + department.getDepartmentName());
            }
        }
        return employeeDao.saveOrUpdate(employee);
    }
    ```
    

**BP303: Include information about failure when throwing exception**

**Problem: Lacking of knowledge about the failure may create difficulty in handling it**

**Type: Reliability**

**Severity: Serious**

- **Bad code / behavior:**
    
    **Exception definition:**
    
    ```java
    public class DepartmentFullException extends Exception {
     
        public DepartmentFullException(String message) {
            super(message);
        }
    }
     
    public class EmployeeNameExistedException extends Exception {
         
        public EmployeeNameExistedException(String message) {
            super(message);
        }
    }
    ```
    
    **Service code:**
    
    ```java
    @Service
    public class EmployeeServiceImpl implements EmployeeService {
     
        private static final Logger LOGGER = LoggerFactory
                .getLogger(EmployeeServiceImpl.class);
     
        private static final String LINE_SEPARATOR = System
                .getProperty("line.separator");
     
        @Inject
        private EmployeeDao employeeDao;
     
        @Inject
        private DepartmentDao departmentDao;
     
        @Override
        public Employee save(Employee employee) throws EmployeeNameExistedException,
                DepartmentFullException {
            if (employee.isNew()) {
                if (employeeDao.countByName(employee.getFirstName()) > 0) {
                    throw new EmployeeNameExistedException("Employee name existed: "
                            + employee.getFirstName());
                }
     
                Department department = employee.getDepartment();
                if (departmentDao.countEmployee(department.getDepartmentId()) > department
                        .getMaxEmployee()) {
                    throw new DepartmentFullException("Department is full: "
                            + department.getDepartmentName());
                }
            }
            return employeeDao.saveOrUpdate(employee);
        }
    ```
    
    **Presentation code:**
    
    ```java
    @Component
    public class EmployeeDetailModel {
     
        private static final Logger LOGGER = LoggerFactory.getLogger(EmployeeDetailModel.class);
     
        @Inject
        private EmployeeService employeeService;
     
        private Employee data;
     
        public void save() {
            try {
                employeeService.save(data);
            } catch (EmployeeNameExistedException e) {
                LOGGER.error("Employee name does not exist", e);
                DialogHelper.showErrorDialog(I18nHelper.getText("EmployeeNameExistedException"));
            } catch (DepartmentFullException e) {
                LOGGER.error("Department is full", e);
                DialogHelper.showErrorDialog(I18nHelper.getText("DepartmentFullException"));
            }
        }
    ```
    

**Description: In above example, it’s difficult for client code to figure out what action should be carried out next, since there is no or only a little hint from the exception**

- **Good code / behavior:**
    
    **Exception definition:**
    
    ```java
    public class DepartmentFullException extends Exception {
     
        private String departmentName;
        private int maxEmployee;
     
        public DepartmentFullException(String message, String departmentName, int maxEmployee) {
            super(message);
            this.departmentName = departmentName;
            this.maxEmployee = maxEmployee;
        }
     
        public DepartmentFullException(String message) {
            super(message);
        }
     
        public String getDepartmentName() {
            return departmentName;
        }
     
        public int getMaxEmployee() {
            return maxEmployee;
        }
    }
     
    public class EmployeeNameExistedException extends Exception {
         
        private String violatedName;
     
        public EmployeeNameExistedException(String message, String violatedName) {
            super(message);
            this.violatedName = violatedName;
        }
     
        public EmployeeNameExistedException(String message) {
            super(message);
        }
     
        public String getViolatedName() {
            return violatedName;
        }
    }
    ```
    
    **Service code:**
    
    ```java
    public class EmployeeServiceImpl implements EmployeeService {
     
        private static final Logger LOGGER = LoggerFactory.getLogger(EmployeeServiceImpl.class);
     
        private static final String LINE_SEPARATOR = System.getProperty("line.separator");
     
        @Inject
        private EmployeeDao employeeDao;
     
        @Inject
        private DepartmentDao departmentDao;
     
        @Override
        public Employee save(Employee employee) throws EmployeeNameExistedException, DepartmentFullException {
            if (employee.isNew()) {
                if (employeeDao.countByName(employee.getFirstName()) > 0) {
                    throw new EmployeeNameExistedException("Employee name existed", employee.getFirstName());
                }
     
                Department department = employee.getDepartment();
                if (departmentDao.countEmployee(department.getDepartmentId()) > department.getMaxEmployee()) {
                    throw new DepartmentFullException("Department is full", department.getDepartmentName(),
                            department.getMaxEmployee());
                }
            }
            return employeeDao.saveOrUpdate(employee);
        }
    ```
    
    **Presentation code:**
    
    ```java
    @Component
    public class EmployeeDetailModel {
     
        private static final Logger LOGGER = LoggerFactory.getLogger(EmployeeDetailModel.class);
     
        @Inject
        private EmployeeService employeeService;
     
        private Employee data;
     
        public void save() {
            try {
                employeeService.save(data);
            } catch (EmployeeNameExistedException e) {
                String errorMsg = I18nHelper.getText("EmployeeNameExistedException", e.getViolatedName());
                LOGGER.error(errorMsg);
                DialogHelper.showErrorDialog(errorMsg);
            } catch (DepartmentFullException e) {
                String errorMsg = I18nHelper.getText("DepartmentFullException", e.getDepartmentName(),
                        e.getMaxEmployee());
                LOGGER.error(errorMsg);
                DialogHelper.showErrorDialog(errorMsg);
            }
        }
    ```
    

**BP304: Always put try..catch in finally (if needed)**

**Problem: Logging information of unusual error may be lost if try..catch is forgotten in finally**

**Type: Reliability**

**Severity: Serious**

- **Bad code / behavior:**
    
    ```java
    List<Employee> employees = employeeDao.getAll();
    String content = "";
    for (Employee employee : employees) {
        content += employee.asCSVFormat();
        content += LINE_SEPARATOR;
    }
    FileWriter fw = null;
    try {
        fw = new FileWriter(new File(filePath));
        fw.write(content.toString());
        fw.flush();
    } catch (IOException e) {
        LOGGER.error("Error occured when writing file", e);
        throw new RuntimeException("Error occured when writing file", e);
    } finally {
        if (fw != null) {
            fw.close();
        }
    }
    ```
    

**Description: If methods invoked from within finally clause can themselves throw exceptions, they must be wrapped inside a try..catch block with adequate logging. This will help to log and analyze any problem that happens when closing the resource (although this is unusual).**

- **Good code / behavior:**
    
    ```java
    List<Employee> employees = employeeDao.getAll();
    String content = "";
    for (Employee employee : employees) {
        content += employee.asCSVFormat();
        content += LINE_SEPARATOR;
    }
    FileWriter fw = null;
    try {
        fw = new FileWriter(new File(filePath));
        fw.write(content.toString());
        fw.flush();
    } catch (IOException e) {
        LOGGER.error("Error occured when writing file", e);
        throw new RuntimeException("Error occured when writing file", e);
    } finally {
        if (fw != null) {
            try {
                fw.close();
            } catch (IOException e) {
                LOGGER.error("Error occured when closing file", e);
            }
        }
    }
    ```
    

**BP305: Always log exception with appropriate severity**

**Problem: Important logging information can be lost when system log level is changed.**

**Type: Reliability**

**Severity: Serious**

- **Bad code / behavior:**
    
    ```java
    protected void Page_Load(object sender, EventArgs args)
    {
        try
        {
           ProcessImportData();
        }
        catch (ExceptionThatNeedImmediateAttention e)
        {
           Logger.Debug("Critical error occured while import employee data", e);
           ShowErrorMessage();
        }
    }
    ```
    

**Description: Although the above exception stack trace is required for determine issues with the application, it is logged with DEBUG level. This log level is unlikely to be used in productive systems; therefore the information can be lost forever.**

- **Good code / behavior:**
    
    Always log the information with its respective severity. It’s always good to check if the specified level is enabled or not to reduce the computational cost to construct log messages. 
    
    ```java
    protected void Page_Load(object sender, EventArgs args)
        {
            try
            {
                ProcessImportData();
            }
            catch (ExceptionThatNeedImmediateAttention e)
            {
                if (Logger.IsErrorEnabled)
                {
                    Logger.Error("Critical error occured while import employee data", e);
                }
                ShowErrorMessage();
            }
        }
    ```
    

# **Resources management**

**BP401: All resources must be closed after used**

**Problem: Forgetting to properly close a resource after used will cause it to be exhausted**

**Type: Efficiency**

**Severity: Critical**

- **Bad code / behavior:**
    
    ```java
    @Override
    public void exportToCSV(String filePath) {
        List<Employee> employees = employeeDao.getAll();
        StringBuilder content = new StringBuilder();
        for (Employee employee : employees) {
            content.append(employee.asCSVFormat());
            content.append(LINE_SEPARATOR);
        }
        FileWriter fw = null;
        try {
            fw = new FileWriter(new File(filePath));
            fw.write(content.toString());
            fw.flush();
        } catch (IOException e) {
            LOGGER.error("Error occured when writing file", e);
            throw new RuntimeException("Error occured when writing file", e);
        }
    }
    ```
    
- **Description:**
    
    Expensive resources must always be cleaned up explicitly, by invoking the **close()** method from the **finally** block that surrounding its initializing place. Otherwise, these resources will soon be exhausted and cause serious consequences to the functionality/availability/scalability of the application.
    
    Here is a list of some resources that are considered expensive:
    
    - Streams (both input and output)
    - Readers
    - Writers
    - Database connections
    - SQL statements
    - Transaction
    - Hibernate session
- **Good code / behavior:**
    
    ```java
    @Override
    public void exportToCSV(String filePath) {
        List<Employee> employees = employeeDao.getAll();
        StringBuilder content = new StringBuilder();
        for (Employee employee : employees) {
            content.append(employee.asCSVFormat());
            content.append(LINE_SEPARATOR);
        }
        FileWriter fw = null;
        try {
            fw = new FileWriter(new File(filePath));
            fw.write(content.toString());
            fw.flush();
        } catch (IOException e) {
            LOGGER.error("Error occured when writing file", e);
            throw new RuntimeException("Error occured when writing file", e);
        } finally {
            if (fw != null) {
                try {
                    fw.close();
                } catch (IOException e) {
                    LOGGER.error("Error occured when closing file", e);
                }
            }
        }
    }
    ```
    
    NOTE: 
    
    - In C#, “using” keyword can be used to replace try ... finally to dispose resource.
    - In Java 7+, the try-with-resources statement could be used to close the resources regardless of whether the try statement completes normally or abruptly: [http://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html](http://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
- **Comment:**
    
    The following approach which delegates the closing task to a helper should be avoided as some of the available libraries (like [org.apache.commons.io](http://org.apache.commons.io/).IOUtils) just silently ignore any exception might happen. 
    
    ```java
    @Override
    public void exportToCSV(String filePath) {
        List<Employee> employees = employeeDao.getAll();
        StringBuilder content = new StringBuilder();
        for (Employee employee : employees) {
            content.append(employee.asCSVFormat());
            content.append(LINE_SEPARATOR);
        }
        FileWriter fw = null;
        try {
            fw = new FileWriter(new File(filePath));
            fw.write(content.toString());
            fw.flush();
        } catch (IOException e) {
            LOGGER.error("Error occured when writing file", e);
            throw new RuntimeException("Error occured when writing file", e);
        } finally {
            IOUtils.closeQuietly(fw);
        }
    }
    ```
    

**BP402: Don’t do lazy initialization unless you need to**

**Problem: Lazy initialization is used for optimizations only and becomes tricky in the presence of multiple threads**

**Type: Efficiency**

**Severity: Critical**

- **Bad code / behavior:**
    
    ```java
    public class EmployeePanel extends JPanel {
     
        private JLabel lblFirstName;
        private JLabel lblLastName;
        private JTextField txtFirstName;
        private JTextField txtLastName;
     
        public EmployeePanel() {
            initUI();
        }
     
        private void initUI() {
            setLayout(new FlowLayout());
            add(getLblFirstName());
            add(getTxtFirstName());
            add(getLblLastName());
            add(getTxtLastName());
        }
     
        private JTextField getTxtFirstName() {
            if (txtFirstName == null) {
                txtFirstName = new JTextField();
            }
            return txtFirstName;
        }
     
        private JTextField getTxtLastName() {
            if (txtLastName == null) {
                txtLastName = new JTextField();
            }
            return txtLastName;
        }
     
        private JLabel getLblFirstName() {
            if (lblFirstName == null) {
                lblFirstName = new JLabel(I18nHelper.getString("EmployeePanel.lblFirstName"));
            }
            return lblFirstName;
        }
     
        private JLabel getLblLastName() {
            if (lblLastName == null) {
                lblLastName = new JLabel(I18nHelper.getString("EmployeePanel.lblLastName"));
            }
            return lblLastName;
        }
    }
    ```
    
- **Description:**
    
    Lazy initialization is the act of delaying the initialization of a field until its value is needed. It is a double-edged sword while decreasing the cost of initializing a class or creating an instance, at the expense of increasing the cost of accessing the lazily initialized field.
    Especially, if two or more threads share a lazily initialized field, it is critical that some form of synchronization be employed, or severe bugs can result.
    Thus, under most circumstances, normal initialization is preferable to lazy initialization.
    
- **Good code / behavior:**
    
    ```java
    public class EmployeePanel extends JPanel {
     
        private JLabel lblFirstName = new JLabel(I18nHelper.getString("EmployeePanel.lblFirstName"));
        private JLabel lblLastName = new JLabel(I18nHelper.getString("EmployeePanel.lblLastName"));
        private JTextField txtFirstName = new JTextField();
        private JTextField txtLastName = new JTextField();
     
        public EmployeePanel() {
            initUI();
        }
     
        private void initUI() {
            setLayout(new FlowLayout());
            add(lblFirstName);
            add(txtFirstName);
            add(lblLastName);
            add(txtLastName);
        }
    }
    ```
    

**Comment:**  When lazy initialization of an instance variable is unavoidable, double-checked-locking mechanism must be used (see the “***Use double-check idiom when lazy-initializing object in threaded context***” best practice)

**BP403: Use double-check idiom when lazy-initializing object in threaded context**

**Problem: If two or more threads share a lazily initialized field, it is critical that some form of synchronization be employed, or severe bugs can result**

**Type: Efficiency**

**Severity: Critical**

- **Bad code / behavior:**
    
    ```java
    @Component
    public class EmployeeImportBatch {
         
        private EmployeeCache employeeCache = null;
         
        public EmployeeCache getEmployeeCache() {
            if (employeeCache == null) {
                synchronized (this) {
                    employeeCache = new EmployeeCache();
                }
            }
            return employeeCache;
        }
    ```
    
- **Description:**
    
    Supposed more than one thread arrive at the getEmployeeCache() method. All the threads finds the employeeCache to be null and they will respectively take turn to initialize the expensive cache, which is not desired.
    A better way is to check employeeCache again in locking mode to see if some other thread has already initialized it.
    
- **Good code / behavior:**
    
    ```java
    @Component
    public class EmployeeImportBatch {
         
        private volatile EmployeeCache employeeCache = null;
         
        public EmployeeCache getEmployeeCache() {
            EmployeeCache result = employeeCache;
            if (result == null) {
                synchronized (this) {
                    result = employeeCache;
                    if (result == null) {
                        employeeCache = result = new EmployeeCache();
                    }
                }
            }
            return employeeCache;
        }
    ```
    

**Pitfall:  Double-check idiom does not work reliably with all JVM (1.5+ only)! But at minimum, should do the “single checked locking” (i.e. put “synchronized” at method declaration)**

**BP202: Do not use Assert at all in the code except for unit tests**

**Problem:** 

**Type:** 

**Severity:** 

**Bad code / behavior:** 

**Description:** 

**Good code / behavior:** 

**Comment:**