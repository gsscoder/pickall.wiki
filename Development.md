## Manifesto
Like the project *motto* says **PickAll** is both **modular** and **extensible**, this means you can develop service in form or **searchers** or **post processors**. 

## Prerequisites
To develop a **PickAll** service you can use any **.NET language**.

Searchers are meant to scrape the web and this is why you have access to `IBrowsingContext` from [AngleSharp](https://anglesharp.github.io/) library via `ActiveContext` property (which is a property of the `SearchContext` bound to your service, in turn available via `Context` property).

A minimal knowledge of **AngleSharp** is required (including basics of [HTML DOM](https://en.wikipedia.org/wiki/Document_Object_Model) and possibly [CSS Selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)).

This my [blog post](https://gsscoder.github.io/scraping-google-with-anglesharp/) on AngleSharp maybe of some help.

## Searcher
To be a **PickAll** searcher a type mush inherit from the [Searcher](https://github.com/gsscoder/pickall/blob/master/src/PickAll/Searcher.cs) base class. The library comes with [built-in searchers](https://github.com/gsscoder/pickall/tree/master/src/PickAll/Searchers) which you can take as example.

A searcher must implement and mark **async** `Task<IEnumerable<ResultInfo>> SearchAsync(string)` method and supply a constructor that accepts a `System.Object` type. The latter is used to allow the searcher to consume an instance of configuration settings.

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
