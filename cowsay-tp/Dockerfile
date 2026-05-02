FROM ubuntu:latest
RUN apt update && apt install -y cowsay && rm -rf /var/lib/apt/lists/*
ENV PATH="/usr/games:${PATH}"
CMD ["cowsay", "moooooo"]
