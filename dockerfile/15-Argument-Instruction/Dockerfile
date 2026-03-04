FROM golang:alpine

ARG app=main

RUN mkdir app
COPY main.go app
RUN mv app/main.go app/{app}.go

EXPOSE 8080

CND go run app/${app}.go