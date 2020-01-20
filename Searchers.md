## Reason
A sercher service is a type that inherits from `Searcher` base class and once configured in a `SearchContext` will try to produce a sequence of `ResultInfo`. Must be a subtype of `Searcher` and must override and mark `async` the following abstract method:
```csharp
Task<IEnumerable<ResultInfo>> SearchAsync(string query)
```

It's also mandatory to define a constructor that accepts a single `object` parameter, used for the settings of the specific searcher.

## Built-In
**PickAll** comes with following built-in searchers:
* **Google**: scrapes first result page of [google.com](https://www.google.com/)
* **DuckDuckGo**: scrapes first result page of [duckduckgo.com](https://duckduckgo.com/)
* **Yahoo**:: scrapes first result page of [yahoo.com](https://yahoo.com/)
* **Bing**: scrapes first result page of [bing.com](https://bing.com/)