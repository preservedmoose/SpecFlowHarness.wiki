A feature file should always follow the same flow as the system.
If the system needs to create one thing before creating another, then the feature file should do the same.

### Background: Prepare the Scenario (for all scenarios)

The Background section is a series of **Given** steps that are executed for all Scenarios in a feature file.

This is useful when you have many scenarios that will require the same setup or object creation.

### Given: Prepare the Scenario

The **Given** section denotes the setup for the test.

This includes everything that is a preparation for the test but is not part of the test itself.
To do so, it should use as simple and quick a way as possible to set up the data or input data to a database.
Where possible (and relevant), always use a direct construction of the data necessary.

It is assumed that there are other tests to cover the **Given** steps elsewhere (where they would be **When** steps).

### When: Test the System

The **When** section is where you actually perform the test.

These are the steps that call the system in order to test its behavior.

The behaviour of these steps must be the behavior of the system itself or the test will have little value; it must be the system under test.  As such, these steps should always try to call the actual code that is used in the system (e.g. a Controller in an MVC project).

In circumstances where this is not possible the system could call the service or class that would be used.

### Then: Compare the results

The **Then** section is where the results of the system output are tested.

These steps should get the result that was generated on the **When** steps and compare it to the table that you created on the .feature file.

As the validation step for the **When** statement, this should ideally use services directly, for performance reasons.
However, it may make sense to call the code used by the system (e.g. a Controller or API call)  to get the results returned for a report or some other UI status information.

Just be careful that the Controller does not perform an action on the data, as this would be a **When** condition.

### Step Names

Creating names for these steps is not easy, but we should try and indicate how they implement their actions.
Something like “we create these measurements” indicates that we are performing an action as part of the step.

For many of these steps, they will be followed with a table; putting a colon at the end of the string is a simple and clear way to indicate this.

    When we create these measurements:
    |....


