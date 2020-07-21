# Create Your StoryBook

The first thing that you need to do is to configure your Scenario.

Before you can do that you will need to create you scenario starting point. 

So add a new Class file in your test solution, call it whatever you want and make sure you inherit from the the **Bard.StoryBook** class. 

In this example we are going to test our highly sophisticated Banking API so I will call mine **BankingStory**.

``` c#
public class BankingStory : StoryBook
{
    // Add our chapters here later..
}
```

For now the class can be empty we'll come back later and fill in the details.

# Configure our Scenario

Now we've created our empty storybook now we can go on to create our **Scenario**

We are going to need two things to configure our Scenario.

* A **System.Net.Http.HttpClient** to call our API
* A function to tell our Scenario how it can log.

``` c#
var scenario = ScenarioConfiguration
                .Configure<BankingStory>(options =>
                {
                    options.UseHttpClient(httpClient);
                    options.Log(output.WriteLine);
                });
```

**Note:** The GitHub repo has some example tests you can see a working example [here](https://github.com/sjclark76/bard/blob/515c7eb9c4490018af6cf4042d0b1fd48c32bd76/Bard/Bard.Tests/BankingTestBase.cs#L14-L32).

# Write Our First Test

We've configured our Scenario now. And although we haven't added anything to our StoryBook, assuming our API is running now we can start by calling it. 

So lets give it a spin by writing a test that calls our fictitious Banking API and creating a new bank account. We expect our API to return a 201 Created response.

``` c#
[Fact]
public void When_creating_a_bank_account()
{
      Scenario
              .When
              .Post("/api/bankaccount/, new BankAccount
                {
                    CustomerName = "Kilian Jornet"
                });

      Scenario
              .Then
              .Response
              .ShouldBe
              .Created();
}
```
And we're done. If we look at the output from our Test we should see some nice logging that includes the request and the response

``` 
****************************************
*             WHEN                     *
****************************************

REQUEST: POST api/bankaccounts
{
  "id": null,
  "isActive": false,
  "customerName": "Kilian Jornet",
  "balance": 0.0
}

RESPONSE: Http Status Code:  Created (201)
Header::Location http://localhost/api/bankaccounts/1
{
  "id": 1,
  "isActive": false,
  "customerName": "Kilian Jornet",
  "balance": 0.0
}```

