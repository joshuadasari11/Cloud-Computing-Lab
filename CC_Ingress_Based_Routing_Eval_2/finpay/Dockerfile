# Stage 1: Build Java application
FROM eclipse-temurin:17-jdk-alpine AS builder

WORKDIR /build
COPY src/ ./src/
RUN mkdir -p out && javac -d out src/*.java

# Stage 2: Lightweight runtime
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app
COPY --from=builder /build/out ./out
COPY public/ ./public/

ENV PORT=8080
ENV FINPAY_PUBLIC=public

EXPOSE 8080

CMD ["java", "-cp", "out", "Main"]
