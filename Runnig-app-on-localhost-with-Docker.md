#### First time
1. Install [Docker](https://docs.docker.com/engine/install/)
2. Clone the repo - `git clone git@github.com:Kabanosk/whisper-website.git`
3. Go to repo directory - `cd whisper-website`
4. Create Docker image - `docker build -t app .`
5. Run Docker container - `docker run --name app_container -p 80:80 app`
6. Go to your browser and type `http://127.0.0.1:80/`

#### Next time

1. Start your Docker container - `docker start app_container`
2. Go to your browser and type `http://127.0.0.1:80/`