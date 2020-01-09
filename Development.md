## Manifesto
Like project *motto* says **PickAll** is both **modular** and **extensible**, this means you can develop service in form or **searchers** or **post processors**. 

## Searcher
To be a **PickAll* searcher a type mush inherit from [Searcher](https://github.com/gsscoder/pickall/blob/master/src/PickAll/Searcher.cs) base class. The library comes with [built-in searchers](https://github.com/gsscoder/pickall/tree/master/src/PickAll/Searchers) which you can take as example.

A search must implement and mark **async** `Task<IEnumerable<ResultInfo>> SearchAsync(string)` method and supply a constructor that accepts a `System.Object` type. The latter is used to allow the searcher to consume an instance of configuration settings.

It follows an example:
```csharp
public class MySearcher : Searcher
{
    public MySearcher(object settings) : base(settings)  
    {
    }

    public override async Task<IEnumerable<ResultInfo>> SearchAsync(string query)
    {
        using (var document = await Context.ActiveContext.OpenAsync("https://www.somewehre.com/")) {
            var form = document.QuerySelector<IHtmlFormElement>("#some_form");
            ((IHtmlInputElement)form["query_field"]).Value = query;
            using (var result = await form.SubmitAsync(form)) {
                var links = from link in result.QuerySelectorAll<IHtmlAnchorElement>("li a")
                            where link.Attributes["href"].Value.StartsWith(
                                "http",
                                StringComparison.OrdinalIgnoreCase)
                            select link;
                return links.Select((link, index) =>
                    CreateResult((ushort)index, link.Attributes["href"].Value, link.Text));
            }
        }
    }
```
