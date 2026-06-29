# Dump Viewer

Dark terminal-style site that receives plain text dumps from a C# app and displays them in a list.

## Deploy

1. Push this folder to a GitHub repo
2. Import into [Vercel](https://vercel.com)
3. Add a **Vercel KV** store (Storage tab → Create KV)
4. Set environment variable:
   - `API_KEY` = any secret string you choose (e.g. `supersecret123`)
5. Deploy

## API

### POST /api/dump
Sends a dump to the site.

```
POST https://your-site.vercel.app/api/dump
x-api-key: your_api_key
Content-Type: text/plain

your dump content here
```

### GET /api/dumps
Returns all dumps (newest first). Optional query params: `limit`, `offset`.

### DELETE /api/delete?id={id}
Deletes a dump by ID. Requires `x-api-key` header.

---

## C# Usage

```csharp
using System.Net.Http;
using System.Text;

static async Task SendDump(string content)
{
    using var client = new HttpClient();
    var req = new HttpRequestMessage(HttpMethod.Post, "https://your-site.vercel.app/api/dump");
    req.Headers.Add("x-api-key", "your_api_key");
    req.Content = new StringContent(content, Encoding.UTF8, "text/plain");
    var res = await client.SendAsync(req);
    Console.WriteLine(res.IsSuccessStatusCode ? "Dump sent!" : "Failed: " + res.StatusCode);
}
```

Call `await SendDump(yourDumpString);` whenever you want to push a dump.
