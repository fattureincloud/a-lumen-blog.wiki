To speed up the initial setup we created a dedicated repository containing only the files needed to launch a Docker container equipped with Composer for project initialization and Apache 2 to serve the API externally, providing a **zero-time configuration environment** to focus only on the things that matter.

You can start [creating a new repository from this template](https://github.com/fattureincloud/a-lumen-blog/generate) and setup the environment:

```bash
cp .env.example .env
docker-compose up -d
docker exec -it a-lumen-blog-backend bash -c "composer create-project --prefer-dist laravel/lumen tmp"
docker exec -it a-lumen-blog-backend bash -c "cd tmp && cp -Rpn . .."
docker exec -it a-lumen-blog-backend bash -c "rm -rf tmp"
```

> What did we just do?

***

**Now you are ready to go!**   
Head to [Description and Requirements](https://github.com/fattureincloud/a-lumen-blog/wiki/Description-and-Requirements) page to start working on the project.
