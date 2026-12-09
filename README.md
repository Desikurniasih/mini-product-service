# mini-product-service

To install dependencies:

```bash
bun install
```

To run:

```bash
bun run index.ts
```

To type check:

```bash
bun check
```

Run `bun fmt` to format the code.

This project was created using `bun init` in bun v1.4.4. [Bun](https://bun.com) is a fast all-in-one JavaScript runtime.

## Run with Docker

Run these commands from the project root (the directory containing `Dockerfile` and `compose.yaml`):

```bash
docker compose up -d --build
```

Then request `http://localhost:3001/products`. The host port is `3001` to avoid conflicting with services already using port `3000`; change the left side of the port mapping if needed. Stop the service with:

```bash
docker compose down
```

On the database's first startup, MySQL creates the `products` table and inserts sample rows from `sql/init.sql`.

