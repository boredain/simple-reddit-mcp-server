# Reddit Sentiment Analyzer - Setup Instructions

This guide will help you set up and run the Reddit Sentiment Analyzer MCP server locally.

## Prerequisites

- Python 3.7 or higher
- pip (Python package manager)

## Setup Steps

### 1. Install Required Dependencies

First, install the required Python packages:

```bash
pip install python-dotenv asyncpraw anthropic httpx mcp
```

### 2. Configure Environment Variables

The application uses environment variables to store API credentials securely.

1. **Copy the example environment file:**
   - You'll find a file named `.env.example` in the project directory
   - This file shows you what credentials are needed

2. **Create your `.env` file:**
   - A `.env` file has already been created with your current credentials
   - If you need to update credentials, edit the `.env` file directly
   - **IMPORTANT:** Never commit the `.env` file to Git (it's already in `.gitignore`)

3. **Get API Credentials (if needed):**

   **Reddit API:**
   - Go to https://www.reddit.com/prefs/apps
   - Create a new application (select "script" type)
   - Copy your `client_id` and `client_secret`
   - Set a user agent string (format: `AppName/Version by YourUsername`)

   **Anthropic API:**
   - Go to https://console.anthropic.com/
   - Create an API key
   - Copy the key (starts with `sk-ant-`)

4. **Update `.env` file with your credentials:**
   ```env
   REDDIT_CLIENT_ID=your_client_id_here
   REDDIT_CLIENT_SECRET=your_client_secret_here
   REDDIT_USER_AGENT=YourAppName/1.0 by YourUsername
   ANTHROPIC_API_KEY=sk-ant-your_key_here
   ```

### 3. Run the Server

Once your `.env` file is configured, run the server:

```bash
python reddit_sentiment_server.py
```

## Verifying Your Setup

If everything is configured correctly:
- ✅ The server should start without errors
- ✅ You should see no warnings about missing environment variables
- ❌ If you see "Missing required environment variables" error, check your `.env` file

## Security Notes

- ✅ The `.env` file is ignored by Git (see `.gitignore`)
- ✅ Never commit credentials to version control
- ✅ Never share your `.env` file with others
- ⚠️ If you accidentally expose credentials, rotate them immediately:
  - Reddit: Delete and recreate your app at https://www.reddit.com/prefs/apps
  - Anthropic: Revoke and create a new key at https://console.anthropic.com/

## Troubleshooting

### Import Error: "dotenv" could not be resolved
**Solution:** Install python-dotenv:
```bash
pip install python-dotenv
```

### Missing required environment variables
**Solution:**
- Check that `.env` file exists in the project root directory
- Verify all four environment variables are set in `.env`
- Ensure there are no typos in variable names

### Reddit API Rate Limits
**Solution:**
- Reddit has rate limits (60 requests per minute)
- Reduce the `limit` parameter when calling the tool
- Add delays between requests if needed

## Next Steps

After setup is complete:
1. The MCP server will be ready to accept requests
2. You can use it to analyze Reddit sentiment for any search query
3. Refer to the main documentation for usage examples

## File Structure

```
Reddit_MCP_Server_Claude_Code/
├── reddit_sentiment_server.py  # Main server code
├── .env                        # Your credentials (local only, not committed)
├── .env.example               # Template for credentials (committed)
├── .gitignore                 # Ensures .env is never committed
└── SETUP.md                   # This file
```
