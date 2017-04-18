1. Go to https://github.com/SeleniumHQ/docker-selenium and select a proper folder (NodeChromeDebug)
2. Replace contents of Dockerfile and entry_point.sh adding necessary changes for video recording
3. Build a docker container using "sudo docker build -t thirdshelf/node-chrome-debug ." command (you have to be in a root folder of your modified git repo)
4. Tag you image with a proper version: sudo docker tag <image_id> thirdshelf/node-chrome-debug:<new_tag>
5. Push image: sudo docker push thirdshelf/node-chrome-debug:<new_tag>