---
tags:
  - architecture
  - web-development
  - front-end
category: Architecture Conventions and Templates
related: Client-Server Architecture, Server-Side vs Client-side operations, REST API, DOM, Popular Stacks and Frameworks
---

# Single Page App

A **Single Page App (SPA)** is a web application that loads one HTML page and then updates the content in the browser with JavaScript (or WebAssembly) instead of requesting a whole new page from the server for each action. Navigation feels instant and app-like because only data travels over the network after the first load. Gmail, Google Maps, and most dashboards are SPAs.

## How It Works

```text
┌─────────────────────────────┐                  ┌─────────────────┐
│           Browser           │                  │     Server      │
│                             │  1. GET /        │                 │
│  ┌───────────────────────┐  │ ───────────────► │ index.html +    │
│  │   SPA (JS bundle)     │  │ ◄─────────────── │ JS/CSS bundle   │
│  │                       │  │                  │                 │
│  │  Router -> Components │  │  2. GET /api/..  │                 │
│  │  State  -> DOM update │  │ ───────────────► │  REST / JSON    │
│  └───────────────────────┘  │ ◄─────────────── │  API            │
└─────────────────────────────┘     JSON only    └─────────────────┘
```

1. The browser requests the app once and receives a shell page plus the JavaScript bundle.
2. The client-side **router** reads the URL and decides which component to show.
3. Components call a [[REST API]] and receive **JSON**, not HTML.
4. The framework updates the [[DOM]] with the new data, with no full page reload.

This is [[Client-Server Architecture]] with a **thick client**: the server mostly provides data and rules, while the browser owns presentation and navigation.

## Core Building Blocks

| Piece | Responsibility |
|-------|----------------|
| **Components** | Reusable UI units combining markup, state, and behavior |
| **Client-side router** | Maps URLs to components using the History API, without page loads |
| **State management** | Holds data shared across components (store, signals, context) |
| **Data layer** | Calls the API, caches responses, handles loading and errors |
| **Build tooling** | Bundles, minifies, and splits code for delivery |

## Client-Side Routing

The router changes the visible view and the address bar without a server round trip.

```text
/orders        -> <OrderList />
/orders/42     -> <OrderDetail id="42" />
/settings      -> <Settings />
```

The server must still return the **same shell page for every route**, because a user can refresh or open `/orders/42` directly. Without that fallback, deep links return 404.

## Example: Blazor WebAssembly SPA in C#

```csharp
// Program.cs (client project, runs in the browser)
var builder = WebAssemblyHostBuilder.CreateDefault(args);
builder.RootComponents.Add<App>("#app");
builder.Services.AddScoped(sp => new HttpClient
{
    BaseAddress = new Uri("https://localhost:5001")
});
await builder.Build().RunAsync();
```

```razor
@page "/products/{Id:int}"
@inject HttpClient Http

@if (product is null)
{
    <p>Loading...</p>
}
else
{
    <h1>@product.Name</h1>
}

@code {
    [Parameter] public int Id { get; set; }
    private Product? product;

    protected override async Task OnParametersSetAsync() =>
        product = await Http.GetFromJsonAsync<Product>($"api/products/{Id}");
}
```

```csharp
// Server: an ASP.NET Core API that serves JSON and the SPA's fallback page
app.MapGet("/api/products/{id}", (int id) => new Product(id, "Keyboard"));
app.MapFallbackToFile("index.html");   // every unknown route returns the SPA shell

public record Product(int Id, string Name);
```

The same shape applies to React, Angular, or Vue: a JavaScript front end talking to a C# API (see [[Popular Stacks and Frameworks]]).

## SPA vs Multi-Page and Server-Rendered Apps

| Aspect | SPA | Multi-Page App (MPA) |
|--------|-----|----------------------|
| Page load | Once, then data only | Full HTML per navigation |
| Perceived speed | Fast after first load | Each click waits on the server |
| First load | Heavier (large bundle) | Lighter |
| SEO | Harder (needs prerendering) | Easy |
| Server load | Lower rendering work | Renders every page |
| Complexity | Higher (state, routing, build) | Lower |
| Typical tech | React, Angular, Blazor WASM | [[MVC]] with Razor views |

## Rendering Options

| Strategy | Where HTML is built | Notes |
|----------|---------------------|-------|
| **CSR** (client-side rendering) | Browser | Classic SPA; blank until JS runs |
| **SSR** (server-side rendering) | Server, then hydrated | Faster first paint, better SEO |
| **SSG** (static generation) | Build time | Great for content that rarely changes |
| **Hybrid** | Mixed per route | Common in modern frameworks |

Frameworks such as Next.js, Nuxt, and Blazor's server-render modes blur the line between SPA and server-rendered apps.

## Advantages

- Smooth, app-like experience with no full reloads
- Clear split: the API can also serve mobile apps and other clients
- Front-end and back-end teams can work and deploy independently
- Can cache assets and work partly offline (service workers)

## Trade-offs

- **Initial load time** - Large bundles delay first paint; use code splitting and lazy loading.
- **SEO and link previews** - Crawlers may not run JavaScript; use SSR or prerendering when it matters.
- **Browser history and deep links** - Must be handled by the router and server fallback.
- **State complexity** - Data duplicated on the client can become stale.
- **Security** - All client code is visible; authorization must be enforced on the server, never only in the UI (see [[Server-Side vs Client-side operations]]).
- **Memory and accessibility** - Long-lived pages can leak memory, and focus and screen-reader behavior on route changes need deliberate handling.

## When to Use

- Highly interactive apps: dashboards, editors, chat, admin tools
- Apps behind a login where SEO is irrelevant
- Systems that need one API shared with mobile or third-party clients

Prefer server-rendered pages for mostly static, content-driven sites where SEO and fast first load matter most.

## Related Concepts

- [[Client-Server Architecture]] - The SPA is a thick client in this model
- [[Server-Side vs Client-side operations]] - Deciding what runs in the browser
- [[REST API]] - The JSON contract an SPA depends on
- [[DOM]] - What the SPA framework updates
- [[MVC]] - The server-rendered, multi-page alternative
- [[MVVM]] - Data-binding pattern similar to many SPA frameworks
- [[Feature-oriented]] - A common way to organize SPA code
- [[Popular Stacks and Frameworks]] - React, Angular, Vue, and Blazor
- [[Full Stack, Front End, and Back End Development]] - SPAs make the front end its own application
- [[InvoiceMe]] - A real React SPA over an Express and MongoDB API
