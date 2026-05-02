FROM ubuntu:latest AS compiler
RUN apt update && \
    apt install build-essential -y && \
    rm -rf /var/lib/apt/lists/*

COPY hello.c /
RUN make hello
FROM ubuntu:latest
COPY --from=compiler /hello /hello
CMD ["./hello"]
