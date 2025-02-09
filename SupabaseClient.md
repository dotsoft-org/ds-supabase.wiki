## SupabaseClient Class

### `SupabaseClient:create(url, key)`
Initializes a new Supabase client. 

**Parameters**:
- `url` (string) - Supabase project URL (e.g., `"https://xyz.supabase.co"`)
- `key` (string) - Supabase API key (anon/public key)  

**Returns**: 
* Initialized `SupabaseClient` instance  

**Example**:
```lua
local client = SupabaseClient:create("https://your-project.supabase.co", "your-anon-key")