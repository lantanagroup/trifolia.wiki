* Re-factor Trifolia.Generation into Trifolia.Export.
* Check if Trifolia.Validation is being used anywhere... If not, remove.
* Consider removing MockObjectRepository from Trifolia.Test and re-factor into pure Moq usage.
* Major: Remove ASP.NET MVC. Requires re-factoring all pages so that they are pure .html pages that only call the api.
* Review Nuget dependencies. Remove un-used dependencies.