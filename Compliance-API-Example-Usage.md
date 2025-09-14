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
4. Select the `compliance:read` scope
5. Click "Generate API Key"

<img width="632" height="438" alt="image" src="https://github.com/user-attachments/assets/87f3f7eb-32d6-4e00-8707-f1914d7f0f82" />

> [!IMPORTANT]
> The raw API key is only shown once after creation. Save it securely as it cannot be retrieved later.

## Set up the sheet

1. **Make sure you have an API key** with the `compliance:read` scope from the instructions above.
2. **Open your desired spreadsheet**
3. **Go to Extensions → Apps Script**
4. **Replace the default code** with the following:

```javascript
// Configuration - Replace with your actual API key
const API_KEY = "YOUR_API_KEY_HERE";
const BASE_URL = "https://tcomm.hivie.tn";

/**
 * Check beatmap compliance and return results as multiple rows.
 * Usage: =CHECK_COMPLIANCE(B2)
 * Columns: Beatmap ID | Status | Notes
 * @param {string} input - Beatmap IDs, URLs, or mixed input from a cell
 */
function CHECK_COMPLIANCE(input) {
    if (!input || input.toString().trim() === "") {
        return [["No input"]];
    }

    try {
        const url = `${BASE_URL}/api/compliance/validate`;

        const options = {
            method: "POST",
            headers: {
                Authorization: `Bearer ${API_KEY}`,
                "Content-Type": "application/json",
            },
            payload: JSON.stringify({
                input: input.toString(),
            }),
        };

        const response = UrlFetchApp.fetch(url, options);

        if (response.getResponseCode() !== 200) {
            return [[`Error: ${response.getResponseCode()}`]];
        }

        const result = JSON.parse(response.getContentText());

        // At this point, you can parse the results however you want.

        // Refer to for more information on the data available in the results, refer to the documentation:
        // https://github.com/Hiviexd/tournament-tracker/wiki/API-Documentation#check-beatmap-compliance

        // In this example, we'll create a table consisting of the beatmap IDs, their compliance status, and their notes.

        let rows = [];

        // Allowed
        (result.allowed || []).forEach((beatmap) => {
            beatmap.beatmapIds.forEach((id) => {
                rows.push([id, "ALLOWED", ""]);
            });
        });

        // POTENTIALLY_DISALLOWED
        (result.partial || []).forEach((beatmap) => {
            beatmap.beatmapIds.forEach((id) => {
                rows.push([id, "POTENTIALLY_DISALLOWED", beatmap.notes || ""]);
            });
        });

        // DISALLOWED
        (result.disallowed || []).forEach((beatmap) => {
            beatmap.beatmapIds.forEach((id) => {
                rows.push([id, "DISALLOWED", beatmap.notes || ""]);
            });
        });

        // ERRORS
        (result.errors || []).forEach((id) => {
            rows.push([id, "ERROR", ""]);
        });

        // If nothing matched
        if (rows.length === 0) {
            rows.push(["No results", "", ""]);
        }

        return rows;
    } catch (error) {
        return [[`Error: ${error.message}`, "", ""]];
    }
}
```

### Usage Instructions

1. **Save the script** (Ctrl+S) and give it a name like "Mappool Compliance Checker"

2. **Authorize the script** if prompted:
   - Click "Review permissions"
   - Choose your Google account
   - Click "Advanced" → "Go to [Project Name] (unsafe)"
   - Click "Allow"

3. **Go back to your Google Sheet** and set up your data:

| A | B | C | D |
|---|---|---|---|
| **Beatmap Input** | **Beatmap ID** | **Status** | **Notes** |
| 1234567,2345678,3456789 | `=CHECK_COMPLIANCE(A2)` | | |

4. Output should be something like this:

<img width="780" height="541" alt="image" src="https://github.com/user-attachments/assets/8edd6cb3-82f6-4b19-9d5a-f203e8c35560" />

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

