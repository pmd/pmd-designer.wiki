# Testing a rule

PMD has its own XML format to describe rule tests and execute them using our test framework. The designer includes a test editor, which allows you to edit such files or create a new one directly as you edit the rule. This is what the panel left of the XPath expression area is for.

See also [the test framework documentation](https://pmd.github.io/latest/pmd_userdocs_extending_testing.html).

## Testing model

A rule test describes 
* the configuration of the rule
* the source on which to run
* the expected violations
* a description (to name the test)

When executing a test, the rule is run on the source with the given configuration, then the violations it finds are compared to the expected ones.

## Adding tests

Tests can be added in one of four ways:
* **From an XML file:** if you already have a test XML file for your tests, you can load all the tests it defines easily:

![Test import example](images/tests/import.gif)

* **From the current source:** A new test case with a default configuration is created, with the source that is currently in the editor

* **With an empty source:** A new test case with a default configuration is created, with an empty source file. You must edit the source yourself then.

* **From an existing test case:** Each test case list item has a "Copy" button which duplicates the test and loads the new one.

## Test status

In the designer, the test panel is a list of test cases. Their status (passing, failing, error, unknown) is color coded. 

<details>
   <summary>Test status color coding examples</summary>

All tests passing (green):

![All green](images/tests/all-green.png)

A failing test (orange):

![Failing](images/tests/failing.png)

</details>

## Loading a test case

Each test has a piece of source, which you can edit independently of the others, when the test is **loaded in the editor**. Additional rule configuration options can be chosen when the test is loaded.

Loading is done with the **Load** button:

![Test import example](images/tests/load.gif)

Only one test case may be loaded at a time. If the loaded test is unloaded, the editor reverts back to the state it had before the first test case was loaded.

## Editing a loaded test case

When a test is loaded, *the source you edit in the code area is the source of the test*. Changes are independent from other tests, and from the piece of source that was previously in the editor.

When a test is loaded, an additional toolbar shows up at the top of the code area:

![Failing](images/tests/toolbar.png)

### Expected violations

The **"Expected violations"** button is used to add or edit the expected violations.

Initially the list of violations is empty. You can add violations by **dragging and dropping nodes** onto the button or its popup, from any control that displays nodes. For example:


![Add violation gif](images/tests/add-violation.gif)


### Test case rule configuration

Rule properties can be configured for each test case independently using the **"Property mapping"** button. For example:

![Configure properties gif](images/tests/property.gif)

This configuration will be used when executing the test to check its status.

## Exporting tests

When you're done editing tests, it's a good idea to save the test file to an XML file. Exporting is done using the **"Export"** button above the list of test cases:


![Configure properties gif](images/tests/export.gif)

Note that the exported file does not contain any information about the rule. The rule must be in a ruleset file somewhere else.

If you want to use PMD's test framework to use the test file in your build, please refer to the conventions explained in [the test framework documentation](https://pmd.github.io/latest/pmd_userdocs_extending_testing.html#where-to-place-the-test-code).

