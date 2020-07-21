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

# Almost Done

We've configured our Scenario now. And although we haven't added anything to our StoryBook, assuming our API is running now we can start by calling it. So lets give it a spin.

``` c#
  When
      .Get("api/bankaccounts/1234");
```



