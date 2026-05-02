FROM ubuntu:latest
COPY hello.txt default_msg.txt
RUN apt update && \
    apt install -y cowsay fortunes && \
    rm -rf /var/lib/apt/lists/*

ENV PATH="/usr/games:${PATH}"
CMD ["sh", "-c", "cat default_msg.txt | cowsay"]
