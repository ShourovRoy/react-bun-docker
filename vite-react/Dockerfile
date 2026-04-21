FROM oven/bun:1
WORKDIR /app

COPY . .

RUN bun install


EXPOSE 5173

ENTRYPOINT [ "bun", "run", "dev" ]