# Development Practices

In order to allow multiple people to efficiently work with a shared codebase, there is no way around a common understanding around what the code should look like, how it should be tested and how much documentation is needed. Of course, this is everybody's point of view, but as a minimal set of rules, please consider the following:

## <a id="codingstandards"></a>Coding Standards

### License header

Weblounge is licensed under the GNU Lesser General Public License. By checking code into the project's subversion repository, the author not only assures that he owns the code's intellectual property, but also agrees to license the code under that same license.

Therefore, every piece of code needs to contain the following license header:

    /*
     *  Weblounge: Web Content Management System
     *  Copyright (c) 2003 - 2012 The Weblounge Team
     *  http://entwinemedia.com/weblounge
     *
     *  This program is free software; you can redistribute it and/or
     *  modify it under the terms of the GNU Lesser General Public License
     *  as published by the Free Software Foundation; either version 2
     *  of the License, or (at your option) any later version.
     *
     *  This program is distributed in the hope that it will be useful,
     *  but WITHOUT ANY WARRANTY; without even the implied warranty of
     *  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
     *  GNU Lesser General Public License for more details.
     *
     *  You should have received a copy of the GNU Lesser General Public License
     *  along with this program; if not, write to the Free Software Foundation
     *  Inc., 51 Franklin Street, Fifth Floor, Boston, MA 02110-1301, USA.
     */

When you followed the description above on how to install the coding styles and templates in Eclipse, the header will be added to every new compilation unit as long as the `Automatically add comments for new methods and types` has been checked in the `Java code templates` settings page.

## <a id="testing"></a>Testing Standards

### Unit tests

Weblounge makes heavy use of [JUnit](http://www.junit.org). JUnit has long become the standard for unit testing in the java world. In the combination with [EasyMock](http://easymock.org), unit testing not only provides powerful means of increasing the code quality but also facilitates change management and code refactoring.

It is considered a base principle that code must not be checked in unless it is reasonably well covered by unit tests.

### Integration tests

Weblounge comes with a full suite of [integration tests](Integration-Tests) which is used to test functionality against the running system rather than on a code base level. After firing up weblounge, make sure that the test site is up and running. At the Weblounge command prompt, type

    > site list

which should yield the following output:

    [ 1 ]   Weblounge Administration Site .......................... STOPPED
    [ 2 ]   Weblounge Test Site .................................... STARTED 


Sites that are currently `STOPPED` can be started by issuing `site <id> start` at the command prompt, so given the above output, you want to make sure that the site with id `2` named `Weblounge Test Site` is started.

Now that everyhting is up and running, take a look at the list of integration tests that are available through the test suite:

    > test list

to get a list of all the available integration tests. Single tests can be executed by issuing `test <id>` at the prompt, while the whole suite of tests is executed using

    > test all

Running the integration test suite, you should get output similar to the following:

    INFO ------------------------------------------------------------------------
    INFO Test Summary:
    INFO ------------------------------------------------------------------------
    INFO JSON Action Test ............................................... SUCCESS
    INFO XML Action Test ................................................ SUCCESS
    INFO ------------------------------------------------------------------------
    INFO ------------------------------------------------------------------------
    INFO SUCCESS: 2 TESTS PASSED
    INFO ------------------------------------------------------------------------
    INFO Total time: 1 seconds 2461 milliseconds 
    INFO Finished at: 2010/03/16 09:33:38 GMT
    INFO ------------------------------------------------------------------------

### Performance and load tests

In order to facilitate in performance and load tests, Weblounge comes ready with a maven setup that integrates [Apache JMeter](http://jakarta.apache.org/jmeter/) for these kinds of tests.

In order to execute them, change directory to your weblounge checkout and enter

    $> mvn -P test chronos:jmetergui

This will bring up the JMeter user interface. Now you need to select the tests you want to run, where `docs/jmeter` might be a good starting point.

## <a id="documentation"></a>Documentation Standards

It is common knowledge in the developer community that good documentation is vital for maintainable and therefore sustainable software development. However, it is also common that this knowledge can be ignored in favor of features, enhancements and the like.

Being an open source software and therefore heavily depending on the goodwill of developers with spare time and energy, it is absolutely critical that Weblounge can provide a low barrier of entry to those developers. This means, that sustainability comes before features, which in turn leads to investing a reasonable amount of time into writing code level documentation as well as tutorials and cookbooks where applicable.

Java comes with a well-established framework for code documentation called [JavaDoc](http://java.sun.com/j2se/javadoc/writingdoccomments). Feel free to take a look at how to do java code documentation like an expert. Also, looking at the source code of the Java Development Kit will give you insights into what your code documentation could look like, given you had a decent amount of time at hand.

### Package

Package documentation should cover the general concepts that are being used throughout the package, along with the principal interfaces and classes that are being used. A good example is provided by the [Java SQL package description](http://java.sun.com/javase/6/docs/api/javax/sql/package-summary.html#package_description).

The package information should be put into a file called `package-info.java` and reside in your package root folder. Generally, the package-info is a java class itself consisting of documentation and a package declaration only. Documentation can be found [here](http://java.sun.com/j2se/1.5.0/docs/tooldocs/windows/javadoc.html#packagecomment).

In order to achieve a decent package documentation, make sure your documentation answers the following questions:

* What problem domain does your package deal with?
* Are there any concepts that the developer should understand?
* What are the different strategies that your package might implement?
* What are the entry points into your package in terms of interfaces and classes?
* What best practices are there to use the package?
* What major requirements need to be met before being able to use the package?
* Is there related external documentation (rfc, specifications) that should be linked?

### Types

By looking at the documentation of a class or an interface, the devloper should have a clear idea as to how the class can be used, what pitfalls there might be in terms of threading, performance etc. Again, a good example can be found in the [URL class](http://java.sun.com/javase/6/docs/api/java/net/URL.html) of the Java Development Kit.

_Documentation body_

* Has a one-sentence description been given on what the class does or describe?
* Is there a description of concepts that should be known to users of the class?
* Are there possible pitfalls in the area of threading, transactions or performance?
* Are any other issues covered that might arise when using the class?
* Have any constraints be documented, like special behaviour of the `equals()` method?
* Are best practices on how to use the class documented?

_Tags_

* Are there related classes or external resources that should be linked using `@see`?

### Methods

As with type documentation, the notes on a method should consist of instructions on what to expect in terms of behaviour when the method is called. Also, the user should be informed about any constraints that might apply to the objects state, the format of input parameters etc. As an example, take a look at the [constructor of the URL class](http://java.sun.com/javase/6/docs/api/java/net/URL.html#URL(java.lang.String,%20java.lang.String,%20int,%20java.lang.String)) of the Java Development Kit.

_Documentation body_

* In general, what does the method do?
* Are there any requirements regarding the format of the input parameters?
* What does the method return with respect to input parameter values or state?
* If applicable, are there any constraints regarding an objects state?
* How are special parameter values (e. g. `null`) handled?
* Does the user know what exceptions are thrown under which circumstances?

_Tags_

* Are the input parameters documented using the `@param` tag?
* Is the return value documented using the `@return` tag?
* Are there related methods that should be linked using `@see`?
* Are the exceptions documented with `@throws`?