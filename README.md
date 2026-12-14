# Recall Knowledge prototype

One HTML file, no build step. The creature is made up.

## Run it in WSL

    mkdir -p ~/recall-knowledge && cd ~/recall-knowledge
    cp /mnt/c/Users/YOUR_NAME/Downloads/{index.html,README.md} .
    code .
    python3 -m http.server 8000

Open http://localhost:8000.

## Put it on GitHub

    git init -b main
    git add .
    git commit -m "Recall Knowledge prototype"
    gh repo create recall-knowledge --public --source=. --push

The last command needs the GitHub CLI (`gh auth login` first).

To host it: repo Settings, Pages, Deploy from a branch, `main`, `/ (root)`.

## Prototype limits

- Everything runs in one browser, so share your screen to playtest.
- The hidden text is in the source code. A real version must keep it on a server.
- Reloading resets all progress.

## Next steps

1. Playtest with one encounter.
2. Add a backend for join codes and live syncing.
3. Add pasting in a stat block.
