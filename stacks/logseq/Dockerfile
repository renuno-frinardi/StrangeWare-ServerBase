# Setup image menggunakan Linux Alpine
FROM alpine:3.20

# Melakukan instalasi curl, unzip, dan jq
RUN apk add --no-cache curl unzip jq

# Menetapkan working directory
WORKDIR /tmp

# Ambil release terbaru dari logseq
RUN RELEASE_URL=$(curl -s https://api.github.com/repos/logseq/logseq/releases/latest \
    | jq -r '.assets[] | select(.name | test("logseq-web-.*\\.zip$")) | .browser_download_url') && \
    curl -L "$RELEASE_URL" -o logseq-web.zip && \
    mkdir -p /dist && \
    unzip logseq-web.zip -d /dist && \
    rm -f logseq-web.zip

# Copy hasil build ke volume bersama
CMD ["sh", "-c", "rm -rf /out/* && cp -r /dist/* /out/ && echo 'Logseq web assets updated.'"]
