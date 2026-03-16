# Ecommerce API

## Running the API

```bash
docker compose up -d
```
## Running the API

```bash
go run cmd/*.go
```

## Adding a new table
1. Create a new migration file under `internal/adapters/postgres/migrations`
```bash
goose -s create create_products sql
```

2. Run the migrations
```bash
goose up
```

3. Generate the SQLC code
```bash
sqlc generate
```

4. Consume it from your services 🚀
