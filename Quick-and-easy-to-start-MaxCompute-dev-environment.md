

**1. Install docker **
See https://github.com/nudbeach/baba-ansible-examples/tree/master/docker

**2. Install notebook container **
run from the node or you can add this to the playbook

`docker pull jupyter/notebook`

**3. Make sure the installation **

`docker run -p 8080:8888 jupyter/notebook jupyter notebook --no-browser`

goto http://[your node ip address]:8080 from your web browser

**4. Update pip **
Run this inside of the container by attaching to it

`pip install --upgrade pip`

**5. Install pyodps**
Run this inside of the container by attaching to it

`pip install 'pyodps[full]'`

**6. Run unittest to make sure the installation**

`python -m unittest discover`

**7. Create a new image by committing**

`docker commit -c='CMD ["jupyter", "notebook", "--no-browser"] ' [existing container name] [your new container name with tag]`

**8. Run jupyter**

`docker run -p 8080:8888 [your container name with tag]`

_Attaching to the container_

`docker exec -i -t [container name] /bin/bash`