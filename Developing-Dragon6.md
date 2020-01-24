We want to make Dragon6 accessible to all. This means accommodating for **all** platforms and regions where possible.

Each class (for stats) needs to have a minimum of these 3 functions:

| Method | Params | Returns | Summary |
|----------|--------------------------|----------------------|-------------------------------------------------------------------------------------------|
| GetAsync | IEnumerable<AccountInfo> | IAsyncEnumerable<T> | Needs to be independent from any other function in the class |
| Get | AccountInfo | Task<T> | Runs Get(new[] { account }) and returns first element |
| Get | IEnumerable<AccountInfo> | Task<IEnumerable<T>> | Creates a list of T, await foreaches GetAsync(), adds to list and returns list once done. |

When testing, make sure the classes have code coverage in the `DragonFruit.Six.API.Tests` project. They should test all platforms, if possible, and test the `Get` function where a single `AccountInfo` is passed and the `TestData.TestAccounts` as well. The `GetAsync` function should **not** need to be tested, as the `Get` functions should be calling them anyway.

If possible, the code should follow the ReSharper config file at the base directory.