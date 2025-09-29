# line-mcp-server

参考：
https://qiita.com/moritalous/items/8789a37b7db451cc1dba

## Docker MCP Pluginをインストール

```bash
wget https://github.com/docker/mcp-gateway/releases/download/v0.9.8/docker-mcp-linux-amd64.tar.gz
tar zxvf docker-mcp-linux-amd64.tar.gz 
mkdir -p ~/.docker/cli-plugins
mv docker-mcp ~/.docker/cli-plugins
chmod +x ~/.docker/cli-plugins/docker-mcp 
```

## line MCPサーバーを有効化

```bash
docker mcp server enable line
# docker mcp server disable line

# 有効化したサーバーの確認
docker mcp server list
```

## サーバーの起動

```bash
docker mcp gateway run
```

## クライアントの登録

Claudeのインストール
https://zenn.dev/kazuwombat/articles/d8789724f10092#mcp%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%AE%E7%99%BB%E9%8C%B2

docker mcp server enable fetch