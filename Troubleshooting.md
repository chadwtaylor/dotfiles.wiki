# Troubleshooting Common Issues


## Postgresql

### When `brew services start postgresql@13` won't cut it

```bash
# 1. Stop PostgreSQL 
brew services stop postgresql@13

# 2. Delete the postmaster.pid
rm -f /opt/homebrew/var/postgresql@13/postmaster.pid

# 3. Start the PostgreSQL again
brew services start postgresql@13
```