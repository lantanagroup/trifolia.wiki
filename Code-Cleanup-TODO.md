* Consider removing MockObjectRepository from Trifolia.Test and re-factor into pure Moq usage.
* Major: Remove ASP.NET MVC. Requires re-factoring all pages so that they are pure .html pages that only call the api.
* Review Nuget dependencies. Remove un-used dependencies.