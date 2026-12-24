### Hi, I'm Adhi Kesava Pandi

.NET developer in Hyderabad with 2+ years on a multi-tenant US healthcare EHR. I work across C#, ASP.NET Core, SQL Server and the front end, mostly on performance fixes, access control and production defects.

My work for clients lives in private repositories, so this profile holds the projects I build on my own time.

**Stack I use day to day**

- **Backend:** C#, ASP.NET Core (MVC and Web API), Entity Framework Core, Dapper, ADO.NET
- **Database:** SQL Server: stored procedures, indexing, query tuning
- **Front end:** Angular, jQuery, Bootstrap, HTML, CSS
- **Testing and tools:** xUnit, Git, Azure DevOps, Visual Studio

**Featured project**

**[OnlineStore](https://github.com/adhikesavap/OnlineStore)** is a full-stack online shop: an ASP.NET Core Web API on .NET 10 with Entity Framework Core, an Angular 22 website and a SQL Server database. It started as an older .NET 7 API and a separate Angular 19 cart, and is now one app.
- Customers search for products, fill a cart, order and see their past orders. Admins manage the products.
- An order and its stock change are one SQL Server transaction, so two customers can't both buy the last item.
- If a price changed while someone was shopping, the order is refused and the new price is shown.
- JWT sign-in, hashed passwords, and roles checked on the server.
- Optimistic concurrency so admins can't overwrite each other's edits.
- 45 xUnit tests against a real SQL Server and 61 Angular tests.
- Docker Compose starts the whole shop with one command, and GitHub Actions runs every test on each push.

Its README explains how each part works and what is left out.

**Other projects**

- **[LabelBridge](https://github.com/adhikesavap/LabelBridge):** a .NET toolkit for Zebra (ZPL) label printing. It has its own 1-bit rasterizer, Code 128 barcodes, signed print jobs and a local print agent.
- **[TraverseScripts](https://github.com/adhikesavap/TraverseScripts):** walks a versioned SQL release tree. It extracts procedures, builds the latest runnable bundle, deploys stop-on-error and detects drift.
- **PoExpedite** (private for now while it's under review): an ASP.NET Core 8 MVC app for tracking overdue purchase orders. It has role-based access with cookie auth, a CSV import that validates every row and saves in one transaction, optimistic concurrency, soft delete, an audit log and 96 xUnit tests.

**How I work**

- **Small commits, one change each.** I write tests for the rules that matter.
- **I measure before I fix.** That means profiling, execution plans and HAR files rather than guesses.
- **I use AI coding assistants** for boilerplate, reviews and exploring options. The design, the debugging and the final call are mine, and I'm happy to walk through any line of code here.

[LinkedIn](https://www.linkedin.com/in/adhikesava)
