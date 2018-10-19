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

-----------------------------------------------------

* docker images	Lokal registery’de mevcut bulunan Image’ları listeler
* docker ps	Halihazırda çalışmakta olan Container’ları listeler
* docker ps -a	Docker Daemon üzerindeki bütün Container’ları listeler
* docker ps -aq	Docker Daemon üzerindeki bütün Container’ların ID’lerini listeler
* docker pull <repository_name>/<image_name>:<image_tag>	Belirtilen Image’ı lokal registry’ye indirir. Örnek: docker pull gsengun/jmeter3.0:1.7
* docker top <container_id>	İlgili Container’da top komutunu çalıştırarak çıktısını gösterir
* docker run -it <image_id|image_name> CMD	Verilen Image’dan terminal’i attach ederek bir Container oluşturur
* docker pause <container_id>	İlgili Container’ı duraklatır
* docker unpause <container_id>	İlgili Container pause ile duraklatılmış ise çalışmasına devam ettirilir
* docker stop <container_id>	İlgili Container’ı durdurur
* docker start <container_id>	İlgili Container’ı durdurulmuşsa tekrar başlatır
* docker rm <container_id>	İlgili Container’ı kaldırır fakat ilişkili Volume’lara dokunmaz
* docker rm -v <container_id>	İlgili Container’ı ilişkili Volume’lar ile birlikte kaldırır
* docker rm -f <container_id>	İlgili Container’ı zorlayarak kaldırır. Çalışan bir Container ancak -f ile kaldırılabilir
* docker rmi <image_id|image_name>	İlgili Image’ı siler
* docker rmi -f <image_id|image_name>	İlgili Image’ı zorlayarak kaldırır, başka isimlerle Tag’lenmiş Image’lar -f ile kaldırılabilir
* docker info	Docker Daemon’la ilgili özet bilgiler verir
* docker inspect <container_id>	İlgili Container’la ilgili detaylı bilgiler verir
* docker inspect <image_id|image_name>	İlgili Image’la ilgili detaylı bilgiler verir
* docker rm $(docker ps -aq)	Bütün Container’ları kaldırır
* docker stop $(docker ps -aq)	Çalışan bütün Container’ları durdurur
* docker rmi $(docker images -aq)	Bütün Image’ları kaldırır
* docker images -q -f dangling=true	Dangling (taglenmemiş ve bir Container ile ilişkilendirilmemiş) Image’ları listeler
* docker rmi $(docker images -q -f dangling=true)	Dangling Image’ları kaldırır
* docker volume ls -f dangling=true	Dangling Volume’ları listeler
* docker volume rm $(docker volume ls -f dangling=true -q)	Danling Volume’ları kaldırır
* docker logs <container_id>	İlgili Container’ın terminalinde o ana kadar oluşan çıktıyı gösterir
* docker logs -f <container_id>	İlgili Container’ın terminalinde o ana kadar oluşan çıktıyı gösterir ve -f follow parametresi ile o andan sonra oluşan logları da göstermeye devam eder
* docker exec <container_id> <command>	Çalışan bir Container içinde bir komut koşturmak için kullanılır
* docker exec -it <container_id> /bin/bash	Çalışan bir Container içinde terminal açmak için kullanılır. İlgili Image’da /bin/bash bulunduğu varsayımı ile
* docker attach <container_id>	Önceden detached modda -d başlatılan bir Container’a attach olmak için kullanılır
* docker run --name mongo -d mongo : mongo image docker hub indirir ve çalıştırır.

## docker machine
* docker-machine ls : çalışan docker bilgilerini listeler
* docker-machine version : docker client ve server bilgilerini listeler
* docker machine help : docker command bilgilerini listeler
* docker-machine env default : docker environment bilgilerini listeler
## docker networks
* docker network ls : network bilgilerini listeler
* docker network inspect <network_id> : network'e ait bilgileri listeler
* docker network create --driver : yeni bir network create eder
* docker network connect : container'a network attach eder
* docker network disconnect : container'dan network'e attach edileni kaldırır.
* docker container run -d --name new_nginx --network my_app_net nginx : my_app_net adında yaratılmış network  de new_nginx container oluşturur
* docker exec -it my_nginx ping new_nginx : my_nginx container içerisinde new_nginx container ping atar


### NOT
*  ping atarken problem olursa aşağıdakileri yapın
* * docker exec -it <container_id> bash komutunu çalıştır
* * apt-get update komutunu çalıştır
* * apt-get install iputils-ping komutunu çalıştır ve y bas 
* * ilgili container içerisinde ping variable olmadığı için çalışmıyordur.

### Centos, curl 
* docker container run --rm -it centos:7 bash
* yum update curl
* ctrl + c -> pass to the docker 
* docker container run --rm -it ubuntu:14.04 bash
* apt-get update && apt-get install -y curl

* docker container run -d --net dude --net-alias search elasticsearch:2 : dude network üzerinde alias bir network oluşturup elastic search 2 container bu network üzerinde çalıştırır.
* docker container run --rm --net dude alpine nslookup search : dude netork üzerindeki adresleri listeler
* docker container run --rm --net dude centos curl -s search:9200
