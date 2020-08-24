Step Definition File :

```
public class BaseHook {
    Map<String, String> requestMap = new HashMap<>();
    Response response;

    @Given("Get and set the API Url")
    public void getAndSetTheAPIUrl() {
        requestMap.put("URL", "http://localhost:3000");
    }


    @Then("Construct the {string} request body with the following data")
    public void constructTheRequestBody(String requestName, DataTable datatable) {
        requestMap.put("RequestName", requestName);
        Map<String, String> inputMap = datatable.asMap(String.class, String.class);
        requestMap.putAll(inputMap);
    }

    @Then("Make a Rest Call to {string} with {string} method")
    public void makeARestCallWithMethod(String path, String method)  throws Throwable {
        requestMap.put("Path", path);
        requestMap.put("RequestMethod", method);
        RestProcessor restProcessor = new RestProcessor();
        response = restProcessor.processRestCall(requestMap);
    }

    @And("Verify if the status code is {string}")
    public void verifyIfTheStatusCodeIs(String statusCode) {
             Assert.assertEquals(String.valueOf(response.getStatusCode()), statusCode, "Status code mismatch");
    }

    @And("Verify if the response contains the following info")
    public void verifyItTheResponseContainsTheFollowingInfo(DataTable datatable) {
        Map<String, String> resultMap = datatable.asMap(String.class, String.class);
        for (Map.Entry<String, String> entry : resultMap.entrySet())
            Assert.assertEquals(response.jsonPath().getString(entry.getKey()), entry.getValue(), entry.getKey() + "doesnt match the expected value");
    }

}