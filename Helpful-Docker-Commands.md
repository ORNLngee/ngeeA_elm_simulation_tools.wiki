## A few helpful commands for managing your Docker environment <br>

You can cleanup ([prune](https://docs.docker.com/config/pruning/)) your environment to remove any images that are unused by taking up space on your computer

**To cleanup unused images:**
```
docker image prune
```

<br>

**You can also remove specific images. E.g.** <br>
First do
```
docker image ls
```
Then identify the ID of the image to remove, e.g. 2bb301e6a312
![Screen Shot 2022-10-06 at 1 30 12 PM](https://user-images.githubusercontent.com/3067369/194379856-98062957-4ee1-4415-a748-8e14fa8bc23b.png)

you can then delete by typing

```
docker image rm -f 2bb301e6a312
```

<br>

**To cleanup old volumes:**
```
docker volume prune
```

<br>

**You can remove any containers you aren't using, however (warning!!) this would remove your ELM or Jupyter containers if not running:**
```
docker container prune
```

<br>

**You can cleanup everything at once using:**
```
docker system prune
```

<br>

The docker system prune command is a shortcut that prunes images, containers, and networks. Volumes are not pruned by default, and you must specify the `--volumes` flag for docker system prune to prune volumes, e.g.

```
docker system prune --volumes
```

<br>

[Return to Home](https://github.com/ORNLngee/ngeeA_elm_simulation_tools/wiki)