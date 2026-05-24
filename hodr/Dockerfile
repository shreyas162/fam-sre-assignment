FROM golang:1.24-alpine AS builder

WORKDIR /app

COPY . .

RUN go mod download

RUN go build -o hodr main.go

FROM alpine:latest

WORKDIR /app

COPY --from=builder /app/hodr .

EXPOSE 8080

CMD ["./hodr"]
