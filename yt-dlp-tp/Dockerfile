FROM ubuntu:latest


WORKDIR /yt-dlp-tp

RUN apt update && \
    apt install python3 curl -y && \
    rm -rf /var/lib/apt/lists/*

RUN curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -o /usr/local/bin/yt-dlp && \
    chmod +x /usr/local/bin/yt-dlp

ENV LC_ALL=C.UTF-8
ENTRYPOINT ["yt-dlp"]

