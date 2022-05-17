## Deploy YMIR on MacOS platform (Apple M1 chip)

Current deploy script ymir.sh only supports Linux platform. For developers that hopes to try YMIR on their own MacOS machines, there are some customized steps:

1. build YMIR backend/web docker image
2. modify .env file
3. modify docker-compose.yml

### Build YMIR docker image
1. Add gcc to ymir/Dockerfile.backend, as the base docker image does not include gcc environment, which are required for some python perquisites.

2. Build backend: 

`docker image docker build -t industryessentials/ymir-backend --build-arg PIP_SOURCE=https://pypi.mirrors.ustc.edu.cn/simple --build-arg SERVER_MODE='dev' -f Dockerfile.backend `

3. Build web docker image:

`docker build -t industryessentials/ymir-web --build-arg NPM_REGISTRY='https://registry.npm.taobao.org' .`

### Manually start docker-compose
1. modify .env file

`add IP address, set ANONYMOUS feedback, change SERVER_RUNTIME to runc.`

2. modify docker-compose.yml

`Remove clickhouse section in docker-compose.yml, as well as the clickhouse depends_on in backend section`

### Optional: start label tool
1. label-studio supports MacOS, so no change is needed.
2. for label-free, which uses `mysql:5.7.22`, an alternative option is `mariadb:10.5.8`

That's it, enjoy your journey!

`docker-compose -f docker-compose.yml down && docker-compose -f docker-compose.yml up -d`