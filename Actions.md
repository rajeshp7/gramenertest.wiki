# Actions

### AlertClose - Close an alert. To close an alert object property and test data are not required.
	Syntax: AlertClose NA NA
	Example: AlertClose NA NA
	
### AlertText - Validate the text in an alert. Object property is not required, but test data is required.
	Syntax: AlertText NA TestData
	Example: AlertText NA alert_text
	alert_text is an example variable, should be defined in test data file. eg: alert_text: "Close the alert"
	
### Click - Click on a button. To click, object property is required, but test data is not required.
	Syntax: Click ObjProp NA
	Example: Click Signin-button
	Signin_button is an example variable, should be defined in the test objects file. eg: Signin_button: '#signin'
	
### Close - Close Browser. To close a browser. Object property and test data are not required.
	Syntax: Close NA NA
	Example: Close NA NA
	
### Color - Validate the color of an item. It only works the object has 'fill' property. Object property and test data are required.
	Syntax: Color ObjProp TestData
	Example: Color Login-button button_color
	Login-button: variable to be defined in the object repository. eg: button: '//span[contains(text(),"LOGIN")]'
	button_color: variable to be defined in the test data. eg: button_color: '#006ECE'
	
### DropdownOptions - Validate the options available in a dropdown. Object property and test data are required.
	Syntax: DropdownOptions ObjProp TestData
	Example: DropdownOptions Home-view_filter_path view_filter_options
	Home-view_filter_path: variable to be defined in the object repository. eg: view_filter_path: '#view_selectpicker'
	view_filter_options: variable to be defined in the test data. eg: view_filter_options: [Respondent, Account] (list of values)
	
### Expression - Execute expressions like addition, subtraction, multiplication and division. Object property is not required, but test data is required.
	Syntax: Expression NA TestData
	Example: Expression NA promoter_val
	promoter_val: variable to be defined in the test data. eg: promoter_val: promoter_val|div|res_count,count_res (variable to store the output | expression | varaible1, variable 2)


### Hover - Hover on to a web element. Object property is required, but test data is not required.
	Syntax: Hover ObjProp NA
	Example: Hover Login-password NA
	Login-password: variable to be defined in the object repository. eg: password: 'heijmskd'

### Input - Input text in a text box. Object property and test data are required.
	Syntax: Input ObjProp TestData
	Example: Input Login-username username
	Login-username: variable to be defined in the object repository. eg:username: '#user-name'
	username: variable to be defined in the test data. eg: username: 'john'	
	
### Launch - Launch application in the browser. Object property is not required, but test data is required.
	Syntax: Launch NA TestData
	Example: Launch NA url
	url: variable to be defined in the test data. eg: url: https://dellvoc-dev.gramener.com/login/
	
### PlaceHolder - Validate the placeholder text. Object property and test data are required.
	Syntax: PlaceHolder ObjProp TestData
	Example: Placeholder Login-username username_placeholder
	Login-username: variable to be defined in the object repository. eg:username: '#user-name'
	username_placeholder: variable to be defined in the test data. eg: username_placeholder: 'Enter Your Email'
	
### Select - Select an option in the dropdown. Object property and test data are required.
	Syntax: Select ObjProp TestData
	Example: Select Home-view_filter_path view_filter
	Home-view_filter_path: variable to be defined in the object repository. eg: view_filter_path: '#view_selectpicker'
	view_filter: variable to be defined in the test data. eg: view_filter: value|2. (selectby | selectvalue. selectby - index, text, value. selectvalue - value to be selected in the dropdown)

### SelectQuery - Execute a select query on a database. Object property is not required, but test data is required.
	Syntax: SelectQuery NA TestData
	Example: SelectQuery NA count_detractors
	count_detractors: variable to be defined in the test data. eg: count_detractors: 'det_count|select val from table' (variable to store output of the query| query)

### Script - Execute a JavaScript or Jquery. Object property is not required, but test data is required.
	Syntax: Script NA TestData
	Example: Script NA script_test
	script_test: variable to be defined in the test data. eg: script_test: 'window.setTimeout(arguments[arguments.length - 1], 5000);'
	
### Text - Verify the text. Object property and test data are required.
	Syntax: Text ObjProp TestData
	Example: Text Home-breadcrumb breadcrumb
	Home-breadcrumb: variable to be defined in the object repository. eg: breadcrumb: "//*[@class='breadcrumb_text']/ol/li[1]/span"
	breadcrumb: variable to be defined in the test data. eg: breadcrumb: 'Survey : 123'
	
### Wait - Wait to execute the next command. Object property is not required, but test data is required.
	Syntax: Wait NA TestData
	Example: Wait NA wait_seconds
	wait_seconds: variable to be defined in the test data. eg: wait_seconds: 30

### Attribute - Verify the presence of element/no data image. Object property and test data are required.
	Syntax: Attribute ObjProp TestData
	Example: Attribute login-zapr_image zapr_no_data
	login-zapr_image: variable to be defined in the object repository. eg: zapr_image: '//*[@id="tgchart"]/img'
	zapr_no_data: variable to be defined in the test data. eg: zapr_no_data: src|https://prism-uat.startv.com/assets/img/zapr_err.png
    In Test Data: attribute of the element|value of the attribute
