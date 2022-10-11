빌드
docker build . -t flexwill/dispatcher:1.1 --platform linux/amd64

푸시
docker push flexwill/dispatcher:1.1

실행
docker run -p 80:80 flexwill/dispatcher:1.1