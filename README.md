# n8n Calendar Synchronization Setup

This Docker Compose setup provides n8n automation workflows to synchronize calendars between Google accounts (work to personal).

## Features

- **Single-way Sync**: Sync events from Google Work Calendar to Google Personal Calendar
- **Smart Filtering**: Only syncs non-private events with [WORK] prefix
- **Conflict Resolution**: Prevents duplicate events
- **Scheduled Execution**: Automatic synchronization every 15 minutes
- **Environment Flexibility**: Single docker-compose file for all environments
- **Traefik Support**: Optional reverse proxy with automatic SSL

## Prerequisites

- Docker and Docker Compose installed
- Google Cloud Console account for Google Calendar API (both work and personal accounts)

## Quick Start

1. **Clone and Setup**
   ```bash
   git clone <your-repo>
   cd home-automation
   cp .env.example .env
   ```

2. **Configure API Credentials**
   Edit the `.env` file with your API credentials (see API Setup section below)

3. **Start the Services**
   
   **Development (SQLite + no Redis):**
   ```bash
   docker-compose up -d
   ```
   
   **Production (PostgreSQL + Redis):**
   ```bash
   docker-compose --profile postgres --profile redis up -d
   ```

4. **Access n8n**
   Open http://localhost:5678 in your browser
   - Username: `admin` (or your configured username)
   - Password: `admin123` (or your configured password)

## API Setup

### Google Calendar API Setup

You'll need to set up OAuth credentials for both your work and personal Google accounts:

1. **Work Account Setup:**
   - Go to [Google Cloud Console](https://console.cloud.google.com/) with your work account
   - Create a new project or select existing one
   - Enable the Google Calendar API
   - Go to "Credentials" → "Create Credentials" → "OAuth 2.0 Client IDs"
   - Set Application type to "Web application"
   - Add authorized redirect URI: `http://localhost:5678/rest/oauth2-credential/callback`
   - Copy Client ID and Client Secret to your `.env` file as `GOOGLE_WORK_CLIENT_ID` and `GOOGLE_WORK_CLIENT_SECRET`

2. **Personal Account Setup:**
   - Repeat the same process with your personal Google account
   - Use different project or same project with different OAuth client
   - Copy credentials to your `.env` file as `GOOGLE_PERSONAL_CLIENT_ID` and `GOOGLE_PERSONAL_CLIENT_SECRET`

## Workflow Templates

### 1. Google Work to Personal Sync (`google-work-to-personal-sync.json`)
- Syncs events from Google Work Calendar to Google Personal Calendar
- Runs every 15 minutes
- Only syncs events from the next 7 days
- Adds [WORK] prefix to event titles
- Filters out private events
- Prevents duplicate events

### 2. Legacy Workflows (Optional)
- `google-to-outlook-sync.json`: One-way sync to Outlook
- `bidirectional-calendar-sync.json`: Bidirectional sync with Outlook

## Configuration

### Environment Variables

| Variable                        | Description                         | Default     |
| ------------------------------- | ----------------------------------- | ----------- |
| `N8N_HOST`                      | n8n hostname                        | `localhost` |
| `N8N_PROTOCOL`                  | Protocol (http/https)               | `http`      |
| `N8N_BASIC_AUTH_USER`           | n8n login username                  | `admin`     |
| `N8N_BASIC_AUTH_PASSWORD`       | n8n login password                  | `admin123`  |
| `DB_TYPE`                       | Database type (sqlite/postgresdb)   | `sqlite`    |
| `GOOGLE_WORK_CLIENT_ID`         | Google Work OAuth Client ID         | Required    |
| `GOOGLE_WORK_CLIENT_SECRET`     | Google Work OAuth Client Secret     | Required    |
| `GOOGLE_PERSONAL_CLIENT_ID`     | Google Personal OAuth Client ID     | Required    |
| `GOOGLE_PERSONAL_CLIENT_SECRET` | Google Personal OAuth Client Secret | Required    |
| `TIMEZONE`                      | System timezone                     | `UTC`       |
| `TRAEFIK_ENABLE`                | Enable Traefik reverse proxy        | `false`     |

### Customizing Sync Behavior

You can modify the workflows to:
- Change sync frequency (modify cron expressions)
- Adjust time ranges (modify `timeMin` and `timeMax` parameters)
- Add filters for specific event types
- Include/exclude specific calendars
- Add notification systems

## Usage

1. **Import Workflows**
   - Go to n8n interface
   - Click "Import from File"
   - Select the workflow JSON files from the `workflows/` directory

2. **Configure Credentials**
   - Set up Google Work Calendar OAuth2 credentials
   - Set up Google Personal Calendar OAuth2 credentials
   - Test the connections

3. **Activate Workflows**
   - Enable the workflows you want to use
   - Monitor execution logs for any issues

## Troubleshooting

### Common Issues

1. **OAuth Authentication Fails**
   - Verify redirect URIs match exactly
   - Check that APIs are enabled in respective consoles
   - Ensure client secrets are correct

2. **Events Not Syncing**
   - Check workflow execution logs
   - Verify calendar permissions
   - Ensure time ranges are appropriate

3. **Duplicate Events**
   - The workflows include duplicate detection
   - Check the comparison logic in the Code nodes

### Logs

View container logs:
```bash
# n8n logs
docker-compose logs -f n8n

# All services
docker-compose logs -f
```

### Data Persistence

- n8n data is stored in Docker volumes
- Workflows and credentials are backed up in the `workflows/` and `credentials/` directories
- Database is stored in `n8n_data` volume

## Security Considerations

- Change default passwords in production
- Use HTTPS in production environments
- Regularly rotate API credentials
- Monitor access logs
- Consider using environment-specific configurations

## Production Setup

For production use:

1. **Database Setup:**
   ```bash
   docker-compose --profile postgres up -d
   ```

2. **Enable Redis for Performance:**
   ```bash
   docker-compose --profile redis up -d
   ```

3. **Traefik Reverse Proxy:**
   - Set `TRAEFIK_ENABLE=true` in your `.env` file
   - Configure your domain in `TRAEFIK_RULE`
   - Set `TRAEFIK_TLS=true` for HTTPS
   - Ensure Traefik is running on your host

4. **Security:**
   - Change default passwords
   - Set strong `N8N_ENCRYPTION_KEY`
   - Use HTTPS in production
   - Regular backup of volumes

## Support

For issues and questions:
- Check n8n documentation: https://docs.n8n.io/
- Review workflow execution logs
- Test individual nodes for connectivity issues