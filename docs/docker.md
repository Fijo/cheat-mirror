# Docker

## Starting a shell in the Docker Alpine container
```sh
docker run -it --rm alpine /bin/ash
```

Options used above:  
- `/bin/ash` is Ash ([Almquist Shell](http://www.in-ulm.de/~mascheck/various/ash/#busybox)) provided by BusyBox  
- `--rm` Automatically remove the container when it exits (`docker run --help`)  
- `-i` Interactive mode (Keep STDIN open even if not attached)  
- `-t` Allocate a pseudo-TTY  

[Source](https://stackoverflow.com/a/35689633/1460712)

## Show logs from all containers
```sh
sudo docker ps -q | xargs -L 1 -P `sudo docker ps | wc -l` sudo docker logs --since 30s -f
```

## Checking all images for updates

Note: This will not run pull or check for updates on different Tags, than the ones used.
Checks for updates of all images present on the host.

```bash
docker images --format "{{.Repository}}:{{.Tag}}" | grep -v "<none>" | while read -r img; do
  local_digest=$(docker inspect --format='{{index .RepoDigests 0}}' "$img" 2>/dev/null | cut -d'@' -f2)
  remote_digest=$(docker buildx imagetools inspect "$img" --format '{{.Manifest.Digest}}' 2>/dev/null)
  
  if [ -z "$local_digest" ] || [ -z "$remote_digest" ]; then
    echo "❓ $img (Local-only or private registry)"
  elif [ "$local_digest" != "$remote_digest" ]; then
    echo "⬆️  UPDATE AVAILABLE: $img"
  else
    echo "✅ Up to date: $img"
  fi
done
```
