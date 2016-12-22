**Common notes**: Layout is a property of the class, but page title is stored as a ViewBag.Title (is used in Layout page default MVC project: `<title>@ViewBag.Title - My ASP.NET Application</title>`).

**Action Link** - [How to specify controller in ActionLink html helper in C#](http://stackoverflow.com/a/6842689);
> @Html.ActionLink("Back", "Index", new { controller = "Home" })

[**DevExpress**](https://www.devexpress.com/) - since FE + BE model matches Web.API RESTful projects better (there should be plugins which can substitute client js-code by server logic. _Table_: table search, table filters, CRUD). [Responsive layout](http://wrapbootstrap.com/preview/WB0R5L90S)

***


* **Inline Functions**: method/property/field of _cshtml class:
     * **@functions** - C# code reuse only, no markup;
     * **@helper** - razor syntax reuse;

> Debugger ->: <p>The value of the <code>HelloMessage</code> method: @HelloMessage("James")</p> (the _cshtml class will be highlighted). In the same way WebPageBase class contains Layout property.

* **Layout**:
     * [Layout for partial view](http://stackoverflow.com/questions/24515187/can-an-asp-net-mvc-partialview-have-a-layout);
     * Proper path: Layout = "~/Views/Shared/_LayoutForPartial.cshtml";
> @{ Layout = null; }

* **Layout - Section**:
     * @RenderBody();
     * @section Header { ... };
     * @RenderSection("Header") and IsSectionDefined("Header");
     * **Optional section**: @RenderSection("Header", false);
     * [RenderSection reference can only exist in Layout, while section definition should be in the view](http://stackoverflow.com/questions/7808377/the-file-views-position-edit-cshtml-cannot-be-requested-directly-because-it), we **can not** set up **section reference** and **section body** in the same view (otherwise an exception will be thrown) <- strange, inconvenient; 
     * Don't mix sections with the rest of view; place at the top or bottom;

* **View / Partial view**:
     * Do not call action method (no business logic = no logic from controller);
     * From another controller: @Html.Partial("../Controller/View", model);
     * From another controller: @Html.Partial("~/Views/Controller/View.cshtml", model);
     * From another controller: @Html.Action("action", "controller", parameters);
     * **View**: No @model at the top;
     * Strongly typed view;
* **Child Action Method**:
     * **Child action** - a controller action that you could invoke from the view using the Html.Action helper;
     * [ChildActionOnly] - a method marked with this attribute can not be called from a controller directly, it can be called only indirectly from a view;