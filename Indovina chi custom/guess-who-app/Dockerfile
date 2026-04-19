# ─────────────────────────────────────────────────────────────────────────────
# Stage 1 — Build React/Vite frontend
# ─────────────────────────────────────────────────────────────────────────────
FROM node:20-alpine AS frontend-builder

WORKDIR /build

# Install frontend dependencies
COPY package*.json ./
RUN npm ci

# Copy source and build
COPY . .
RUN npm run build
# Output: /build/dist


# ─────────────────────────────────────────────────────────────────────────────
# Stage 2 — Production image (Express + Socket.io + built frontend)
# ─────────────────────────────────────────────────────────────────────────────
FROM node:20-alpine

WORKDIR /app

# Install only server production dependencies
COPY server/package*.json ./
RUN npm ci --omit=dev

# Copy server code
COPY server/server.js ./

# Copy built frontend into the directory Express will serve
COPY --from=frontend-builder /build/dist ./public

# ── Persistent data volume (scoreboard.json + sets.json) ─────────────────────
# Mount a host directory or named volume here to survive container restarts:
#   docker run -v ./data:/data ...
VOLUME ["/data"]

# ── Environment ───────────────────────────────────────────────────────────────
ENV NODE_ENV=production
ENV PORT=3000
ENV DATA_DIR=/data

EXPOSE 3000

CMD ["node", "server.js"]
