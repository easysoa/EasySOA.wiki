## To run a specific test with maven : 

    mvn -Dtest=className test

## How to use common test classes in differents projects ?

Situation : There are some service mocks in the HTTP discovery project thaht I want to re-use in another project. These mocks are packaged in src/test/java so they are unavailable in other projects, even with a dependency.

One solution is to create a separated project containing only the mock code and then add dependencies in other projects to get access to the mock classes. Of course, the mock package must be in src/main/java to be usable. In addition, you need to set the dependency scope to 'test' to avoid to have the mock classes in the final jar.

See http://stackoverflow.com/questions/174560/sharing-test-code-in-maven#174670

Another solution, which avoid to create a specific project, is to use the following goal :
<goals>
    <goal>test-jar</goal>
</goals>

See : http://stackoverflow.com/questions/174560/sharing-test-code-in-maven

