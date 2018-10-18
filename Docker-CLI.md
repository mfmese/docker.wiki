# Docker CLI
* docker version : docker kurulumunun doğru çalışıp çalışmadığını. docker cli (client) ve docker daemon (server) versionlarını vermektdir.
* docker pull hello-world : dockerhub dan hello-world image download eder.
* docker images : indirdiğimiz docker image'lerini görüntüler.
* docker run hello-world : docker image üzerinden docker container yaratır. 
* docker ps : çalışan containerları listeler. Bu listede hello-world yoktur çünkü bir defaya mahsus çalıştı ve çıktı.
* docker ps -a : çalıştırılan ve çıkan containerları listeler. 
* docker inspect <container_id> : container hakkında daha detaylı bilgi verir.
* docker start -a <container_id> : container yeniden başlatılır.  -a parametresi stop durumda olan containerı tekrar başlatılırken terminal'in container'a tekrar attach edilmesinin istendiğini belirtmektedir. -a parametresi olmaz ise ekrana hello world yazısı bazılmaz fakat container çalıştırılmış olur. 
* docker logs <container_id> : çalışan container ait çıktıları göstermektedir. 

* docker rm <container_id> : container siler.
* docker rm -f <container-id> : -f parametresi ile çalışır durumda olan container bile silinir. 

* docker run -pd 8080:80 nginx : Nginx image indirip 8080 portunda sunarak çalıştırmaktadır. -d parametresi terminalin kitlenmesini  önleyerek çalıştırır. -p port bilgisidir. localhost:8080 üzerinden erişim sağlanır. 8080 üzerinden gelen istekler nginx üzeirinde configure edilmiş 80 portuna yönlendirilir.
* docker exec -it <container_id> /bin/bash : container için bir bash shell açmaktadır. -i interaktif terminal -t ise terminal attach olmasını belirtir. 
* docker kill <container_id> : container dan çıkışı sağlar.