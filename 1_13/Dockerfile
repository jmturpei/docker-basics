FROM golang:1.16

WORKDIR /usr/src/app
ENV REQUEST_ORIGIN=https://example.com
ENV PORT=8080

EXPOSE 8080

COPY . .

RUN go build
RUN go test ./...
CMD ["./server"]
