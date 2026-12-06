# Multi-Stage Dockerfile Practice – 4 Different Languages

## 1. Node.js – Multi-Stage Production Build

**Dockerfile**

    # Stage 1: Builder
    FROM node:22-alpine AS builder
    WORKDIR /app
    COPY package*.json ./
    RUN npm ci
    COPY . .
    RUN npm run build

    # Stage 2: Production
    FROM node:22-alpine AS production
    WORKDIR /app
    ENV NODE_ENV=production
    COPY package*.json ./
    RUN npm ci --omit=dev
    COPY --from=builder /app/dist ./dist
    EXPOSE 3000
    CMD ["node", "dist/index.js"]


## 2. Python – Flask Multi-Stage Build

**Dockerfile**

    # Stage 1: Builder
    FROM python:3.12-slim AS builder
    WORKDIR /app
    RUN python -m venv /opt/venv
    ENV PATH="/opt/venv/bin:$PATH"
    COPY requirements.txt .
    RUN pip install --no-cache-dir -r requirements.txt
    COPY . .

    # Stage 2: Production
    FROM python:3.12-slim AS production
    WORKDIR /app
    ENV PATH="/opt/venv/bin:$PATH"
    COPY --from=builder /opt/venv /opt/venv
    COPY --from=builder /app /app
    EXPOSE 5000
    CMD ["python", "app.py"]


## 3. Java – Spring Boot Multi-Stage Build

**Dockerfile**

    # Stage 1: Maven Builder
    FROM maven:3.9-eclipse-temurin-21 AS builder
    WORKDIR /app
    COPY pom.xml .
    RUN mvn dependency:go-offline
    COPY src ./src
    RUN mvn clean package -DskipTests

    # Stage 2: Production Runtime
    FROM eclipse-temurin:21-jre-alpine AS production
    WORKDIR /app
    COPY --from=builder /app/target/*.jar app.jar
    ENTRYPOINT ["java", "-jar", "app.jar"]


## 4. Go – Multi-Stage Build with Minimal Runtime

**Dockerfile**

    # Stage 1: Builder
    FROM golang:1.24-alpine AS builder
    WORKDIR /app
    COPY go.mod go.sum ./
    RUN go mod download
    COPY . .
    RUN CGO_ENABLED=0 GOOS=linux go build -o application .

    # Stage 2: Minimal Runtime
    FROM alpine:3.21 AS production
    WORKDIR /app
    RUN addgroup -S appgroup && adduser -S appuser -G appgroup
    COPY --from=builder /app/application ./application
    USER appuser
    EXPOSE 8080
    ENTRYPOINT ["./application"]