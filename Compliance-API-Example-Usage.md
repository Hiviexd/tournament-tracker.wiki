This article serves as a straightforward guide on how to use the Mappool Compliance API in your mappooling sheets. The guide is written with non tech-savvy people in mind.

> [!CAUTION]
> When using the Mappool Compliance API in your pooling sheet, it's highly recommended you invoke the API as little as possible to avoid rate limiting. Try to have the cell function `=CHECK_COMPLIANCE(cell)` run once somewhere rather than run it once per cell for example.

## Create an API key

> [!WARNING]
> You need to create an API key through the Tournament Tracker website, not the osu! API; your osu! API v1 key will not work for this.

1. Log in to [the Tournament Tracker website](https://tcomm.hivie.tn/) with your osu! account

![](https://nats.are-la.me/4ZKGWQN.png)

2. Navigate to Settings, you'll find the "API Keys" section

![](https://nats.are-la.me/8ZDh4qr.gif)

3. Provide a descriptive name for your key
4. Select the `beatmaps:read` scope
5. Click "Generate API Key"

![](https://nats.are-la.me/7JxUg3i.png)

> [!IMPORTANT]
> The raw API key is only shown once after creation. Save it securely as it cannot be retrieved later.

## Set up the sheet

1. **Make sure you have an API key** with the `beatmaps:read` scope from the instructions above.
2. **Open your desired spreadsheet**
3. **Go to Extensions → Apps Script**
4. **Replace the default code** with the following:

```javascript
// Configuration - Replace with your actual API key
const API_KEY = 'YOUR_API_KEY_HERE';
const BASE_URL = 'https://tcomm.hivie.tn';

/**
 * Check beatmap compliance and return results in 4 cells
 * Usage: =CHECK_COMPLIANCE(B2)
 * @param {string} input - Beatmap IDs, URLs, or mixed input from a cell
 */
function CHECK_COMPLIANCE(input) {
  if (!input || input.toString().trim() === '') {
    return [['No input']];
  }
  
  try {
    const url = `${BASE_URL}/api/beatmaps/check`;
    
    const options = {
      'method': 'POST',
      'headers': {
        'Authorization': `Bearer ${API_KEY}`,
        'Content-Type': 'application/json'
      },
      'payload': JSON.stringify({
        'input': input.toString()
      })
    };
    
    const response = UrlFetchApp.fetch(url, options);
    
    if (response.getResponseCode() !== 200) {
      return [[`Error: ${response.getResponseCode()}`]];
    }
    
    const result = JSON.parse(response.getContentText());

    // At this point, you can parse the results however you want.
    // In this example, we'll just return the results' beatmap IDs in 4 columns.
    
    const approved = (result.allowed || []).map(beatmap => beatmap.id).join(', ');
    const partial = (result.partial || []).map(beatmap => beatmap.id).join(', ');
    const disallowed = (result.disallowed || []).map(beatmap => beatmap.id).join(', ');
    const errors = (result.errors || []).join(', ');
    
    return [[approved, partial, disallowed, errors]];
    
  } catch (error) {
    return [[`Error: ${error.message}`, '', '', '']];
  }
}
```

### Usage Instructions

1. **Save the script** (Ctrl+S) and give it a name like "Mappool Compliance Checker"

2. **Authorize the script** when prompted:
   - Click "Review permissions"
   - Choose your Google account
   - Click "Advanced" → "Go to [Project Name] (unsafe)"
   - Click "Allow"

3. **Go back to your Google Sheet** and set up your data:

| A | B | C | D | E |
|---|---|---|---|---|
| **Beatmap Input** | **Approved** | **Partial** | **Disallowed** | **Errors** |
| 1234567,2345678,3456789 | `=CHECK_COMPLIANCE(A2)` | | | |

> [!NOTE]
> If you use the code above verbatim, the `CHECK_COMPLIANCE` function will automatically fill cells B2, C2, D2, and E2 with the approved, partial, disallowed, and error beatmap IDs respectively.

> [!TIP]
> Examples of supported input formats:
>
> ```text
> # Single beatmap ID
> 1234567
>
> # Multiple IDs (comma-separated)
> 1234567,2345678,3456789
>
> # Mixed with URLs
> 1234567, https://osu.ppy.sh/beatmapsets/123#osu/2345678
>
> # Line-separated
> 1234567
>2345678
> 3456789
>
> # Beatmapset URLs
> https://osu.ppy.sh/beatmapsets/123#osu/456
> ```

