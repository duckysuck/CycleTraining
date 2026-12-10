# Deploy on the VPS (Traefik)

```sh
git clone https://github.com/duckysuck/CycleTraining.git ~/apps/cycletraining
cd ~/apps/cycletraining/deploy
cp .env.example .env   # set the four values to match Traefik
docker compose up -d
```

Update later: `git pull` in the repo folder. The site folder is mounted read-only, so no restart is needed.
Remove: `docker compose down` in `deploy/`.
