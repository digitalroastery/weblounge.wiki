There are many ways to implement integration or black box test, and a number of frameworks are available of this task. In order to get automated testing of sites up and running quickly that is integrated with Weblounge, there is an easy and straightforward way of defining this kind of tests. Tests allow you to

* Send HTTP requests and test for various attributes of their response
* Test for a list of possible HTTP response codes
* Ensure that a certain path of HTML tags exists or does not exist
* Make sure a certain piece of content exists or does not exist
* Turn whitespace and case handling on and off
* Use regular expressions when matching tag contents

Most of the assertions use a `path` to point at HTML or XML elements of the response body and [XPath](http://www.w3.org/TR/xpath/)  is used to identify these paths, allowing authors of test cases to be very flexible in how they address content elements. In the case of `equals` and `not-equals` functionality, support for regular expressions has been implemented as well.

## Creating Test Definitions
Tests can be grouped in a single test definition, which can then bed topped into `<site root>/tests` in order to become available. Multiple test definitions may be dropped into that place, so that tests can be grouped in a logical way. In addition, every test can contain multiple test cases, which allows for further grouping of related functionality that is to be tested.

Test files are in general following the structure outlined below:

	<test 
	    xmlns="http://www.entwinemedia.com/weblounge/3.0/test" 
	    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	    xsi:schemaLocation="http://www.entwinemedia.com/weblounge/3.0/test 
	    http://www.entwinemedia.com/xsd/weblounge/3.0/test.xsd">

		<!-- name of the test suite -->
		<name><![CDATA[My Test Suite]]</name>

		<!-- first test case -->
		<test-case>
			<!-- name of the test case -->	    
			<name><![CDATA[First Test Case]]</name>
		
			<!-- request to send -->
			<url method="get">/welcome</url>
			<parameter name="language">english</parameter>
			<parameter name="query">client</parameter>
		
			<!-- assertions -->
			<assert-status>200,304</assert-status>
			<assert-exists>
				<path>//div[@id='main]/h1</path>
			</assert-exists>
			...
		</test-case>
		
		<test-case>
			<!-- name of the test case -->	    
			<name><![CDATA[Second Test Case]]</name>
			...
		</test-case>
		...
	</test>

See the section on Assertsions below to learn how these tests are written.

## Executing Tests
In order to execute an integration test, go to the OSGi container's commandline and execute `test list` or even simpler `tests`, which will list all of the available integration tests.

	weblounge> test list
	
	WEBLOUNGE CONTENT TESTS
	   ID|Name
	    1|Files Test
	    2|HTML Action Test
	    ...
	WEBLOUNGE ENDPOINT TESTS
	   ID|Name
	   12|Files Endpoint Test
	   13|Page Endpoint Test
	    ...
 	
	Weblounge Test Site
	   ID|Name
	   16|My Test Suite

Tests are presented in a grouped manner, with the tests provided by Weblounge first and the site specific tests next. In this case, the "Weblounge Test Site" specifies one test suite called "My Test Suite", and it has been registered as test 16.

#### Executing all tests
In order to run all integration tests at one, type `test all` at the command prompt and see the test output run by in the logs. Once all the tests have been run, a summary is printed out that will look similar to the following output:

	weblounge> test all
	...
	------------------------------------------------------------------------
	Test Summary:
	------------------------------------------------------------------------
	 1 Files Test .................................................. SUCCESS
	 2 HTML Action Test ............................................ SUCCESS
	 3 I18n Test ................................................... SUCCESS
	 4 Images Test ................................................. SUCCESS
	 5 JSON Action Test ............................................ SUCCESS
	 6 Java Server Pages Test ...................................... SUCCESS
	 7 Page Content Test ........................................... SUCCESS
	 8 Protected Static Resources Test ............................. SUCCESS
	 9 Response Cache Test ......................................... SUCCESS
	10 Static Resources Test ....................................... SUCCESS
	11 XML Action Test ............................................. SUCCESS
	12 Files Endpoint Test ......................................... SUCCESS
	13 Page Endpoint Test .......................................... SUCCESS
	14 Previews Endpoint Test ...................................... SUCCESS
	15 Search Endpoint Test ........................................ SUCCESS
	16 Homepage Tests .............................................. SUCCESS
	------------------------------------------------------------------------
	------------------------------------------------------------------------
	SUCCESS: 16 TESTS PASSED
	------------------------------------------------------------------------
	Total time: 30 seconds 57330 milliseconds
	Finished at: 2012-09-19T12:28:05Z
	------------------------------------------------------------------------
	
#### Executing a single test
To execute a single test, type `test <test number>` at the command prompt:

	weblounge> test 16
	...
	------------------------------------------------------------------------
	Test Summary:
	------------------------------------------------------------------------
	16 Homepage Tests .............................................. SUCCESS
	------------------------------------------------------------------------
	------------------------------------------------------------------------
	SUCCESS: 1 TESTS PASSED
	------------------------------------------------------------------------
	Total time: 30 seconds 57330 milliseconds
	Finished at: 2012-09-19T12:28:05Z
	------------------------------------------------------------------------

## Assertions
### Checking the response status
#### assert-status
This assertion check that either one or one out of a list of possible HTTP status codes are set when the response is received from Weblounge. HTTP Status codes are listed as the tag body and separated by a comma if there is more than one possible status.

_Examples:_

Asserting that a given HTTP status code is returned:

	<assert-status>200</assert-status>

Asserting that one out of a number of possible HTTP status codes is returned:

	<assert-status>200,304</assert-status>

### Looking for HTML structures
#### assert-exists
Checks for the existence of a given path within the HTML or XML structure within the response body.

_Examples:_

Asserting that there is an `h1` tag nests inside the main `div` container:

	<assert-exists>
		<path>//div[@id='main']/h1</path>	
	</assert-exists>

#### assert-not-exists
Ensures that a given path does not exist in the HTML or XML structure returned by the response body.

_Examples:_

Asserting that there is no `h2` tag nests inside the main `div` container:

	<assert-not-exists>
		<path>//div[@id='main']/h2</path>	
	</assert-not-exists>

### Matching content
#### assert-equals
Ensures that a given piece of content can be found in the location specified by the path. The assertion will require an exact match in order to pass, unless it is configured to be less restrictive in terms of whitespace and case handling. Use the `ignorewhitespace` attribute to specify whether differences in whitespace should be ignored and `ignorecase` to ignore differences in character casing.

In order to add more flexibility in content matching, a `regularexpresssion` attribute has been added which, when set to true, specifies that the contents of `value` should be interpreted as a regular expression.

_Examples:_

Asserting that the `h1` header contains the words "Welcome to Weblounge", where additional or missing whitespaces are ignored but the casing needs to match.

	<assert-equals ignorewhitespace="true" ignorecase="false">
		<path>/html/body/h1</path>
		<value>Welcome to Weblounge</value>
	</assert-equals>

Asserting that the same `h1` header matches the given regular expression. Make sure to include the regular expression in a `CDATA` section, as it may well contain characters that break the xml structure of the test definition.

    <assert-equals regularexpression="true">
      <path>/html/body/h1</path>
      <value><![CDATA[^hello world i am [\w]* now$]]></value>
    </assert-equals>

#### assert-not-equals
Ensures that a piece of content specified by a path does not match a given value. The assertion will require an exact match in order to pass, unless it is configured to be less restrictive in terms of whitespace and case handling. Use the `ignorewhitespace` attribute to specify whether differences in whitespace should be ignored and `ignorecase` to ignore differences in character casing.

In order to add more flexibility in content matching, a `regularexpresssion` attribute has been added which, when set to true, specifies that the contents of `value` should be interpreted as a regular expression.

_Examples:_

Asserting that the `h1` header does not match the words "Welcome to Weblounge", where additional or missing whitespaces are ignored but the casing needs to match.

	<assert-not-equals ignorewhitespace="true" ignorecase="false">
		<path>/html/body/h1</path>
		<value>Welcome to Weblounge</value>
	</assert-not-equals>

Asserting that the same `h1` header does not match the given regular expression. Make sure to include the regular expression in a `CDATA` section, as it may well contain characters that break the xml structure of the test definition.

    <assert-not-equals regularexpression="true">
      <path>/html/body/h1</path>
      <value><![CDATA[^hello world i am [\w]* now$]]></value>
    </assert-not-equals>
