## Running with Docker
### Database
```bash
docker run --net host -it -d --name mongo mongo:latest 
```
### Semantic Search Engine
1. Go to the [semantic_search_server](https://github.com/bounswe/bounswe2022group3/tree/master/app/semantic_search_server) folder
2. Build the docker image with `docker build -t semantic:latest .`
3. Run the container with `docker run --name semanticsearch -d -p 9060:9060 semantic`

### Annotation Server
1. Go to the [annotation_server](https://github.com/bounswe/bounswe2022group3/tree/master/app/annotation_server) folder.
2. Create a `.env` file **in the `src` folder** with the following content
```bash
DB=mongodb://localhost:27017/annotation
PORT=4000
FRONTEND_URL = http://localhost:8008
JWT_AC_KEY = verysecretvalue_ac
JWT_REF_KEY = verysecretvalue_ref
```
3. Build the docker image with `docker build -t annotation:latest .`
4. Run the container with `docker run --name annotation -d --net host annotation:latest`

### Backend
#### Setting up the environment
1. Go to the server **folder**
2. Create a `.env` file in `src/` folder with the following variables
```bash
PORT=5000
GMAIL_USERNAME=bucademy@gmail.com
GMAIL_PASSWORD=<EMAIL_PASSWORD>
JWT_AC_KEY = verysecretvalue_ac
JWT_REF_KEY = verysecretvalue_ref
FRONTEND_URL = http://localhost:8008
DB=mongodb://localhost:27017/bucademy
SEMANTIC_SEARCH_SERVER_URL=http://localhost:9060
```
3. Build the docker image with `docker build -t server:latest .`
4. Run the container with `docker run --net host -it -d --name server server:latest`

### Frontend
#### Setting up the environment
1. Go to the client folder
2. Update the `API_URL` variable in `next.config.json` file. In our case, set it to `http://localhost:5000`
2. Update the `ANNOTATION_API_URL` variable in `next.config.json` file. In our case, set it to `http://localhost:4000`
#### Building and running 
```bash
docker build -t client:latest .
docker run --net host --name front client:latest
```
Go to localhost:8008 in your browser

### Mobile
1. First of all, you must have flutter installed in your machine. Since installation process varies between different operating systems, you can check out the [installation documentation](https://docs.flutter.dev/get-started/install)
2. Similarly, you must install [Android Studio](https://developer.android.com/studio) and launch an emulator
3. Go to the [mobile][https://github.com/bounswe/bounswe2022group3/tree/master/app/mobile] folder
4. After making sure the emulator is running, run `flutter run`