# PostgreSQL + MCP Server

Docker Compose setup for PostgreSQL and the [Postgres MCP](https://github.com/crystaldba/postgres-mcp) server.

## Get the `postgres-mcp` folder

The `postgres-mcp` directory is a separate Git repository. From this project directory, clone it with:

```bash
git clone https://github.com/crystaldba/postgres-mcp.git postgres-mcp
```

If the directory already exists, update it instead:

```bash
git -C postgres-mcp pull
```

## Configure

Create or edit `.env` in this directory and set the connection string used by the MCP container:

```dotenv
MCP_DATABASE_URI=postgresql://USER:PASSWORD@postgres:5432/DATABASE
```

Use `postgres` as the hostname when connecting from the Compose network. Keep `.env` private and do not commit credentials.

PostgreSQL data is persisted at `/mnt/pgsql/data` on the host. The Compose file also binds PostgreSQL to `100.103.240.83:5432`; change that address in `docker-compose.yml` if it is not assigned to this machine.

## Start and manage

Run these commands from the directory containing `docker-compose.yml`:

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f pgsql-mcp
docker compose down
```

The MCP server listens on `127.0.0.1:8776` on the host and runs in **restricted** access mode.

## Restricted-mode query timeout

Restricted mode limits each SQL statement to 30 seconds. If a tool reports `Query execution timed out after 30 seconds in restricted mode`, try narrowing the query or asking for a smaller result. Avoid running expensive schema-wide queries. The 30-second limit is enforced by the MCP server; changing a PostgreSQL timeout setting alone will not remove it. Do not switch to unrestricted mode for a production database just to bypass the limit.
