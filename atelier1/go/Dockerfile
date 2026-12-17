FROM golang:1.22-alpine AS build
WORKDIR /src
COPY main.go .
RUN CGO_ENABLED=0 go build -o /serveur main.go

FROM alpine:3.20
COPY --from=build /serveur /serveur
EXPOSE 8080
CMD ["/serveur"]