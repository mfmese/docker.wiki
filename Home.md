# Nedir?
*  2013 yılında Solomon Hykes tarafından geliştirilmiştir. Yaptığı sunumda yanlışlıkla Hello world yerine Hello wowlrd sunumda yazdırmıştır.
* Dünyada en çok kullanılan yazılım container platformudur. 
* Linux kernel'e 2008 yılında eklenen Linux Container (LXC) üzerinde kurulu bir teknolojidir. LXC aynı işletim sistemi içerisinde birbirinden izole edilmiş bir biçide çalışan container sağlamaktadır.
* izole edilmesinin amacı container'ların güvenliğini aynı host üzerinde diğer container'lara karşı korumaktır.
* VMware, Xen, Hyper-V gibi sanallaştırma platformları fiziksel veya sanal bilgisayarlar üzerinde faklı işletim sistemleri kurulmasına olanak tanımaktadır. Fakat LXC gibi containerlar ortak işletim sistemini kullanmaktadırlar. 
* Docker LXC'nin zengin mirasının üzerine oluşturulmuştur. LXC de manuel olarak yapılan işlemleri ustaca paketleyerek standart hale getirmiştir. 
* Docker birden çok process yerine tek process çalıştırması containerların tekrar tekrar kolaylıkla ve genişletilebilir ve daha anlaşılır bir biçimde kullanılmasını sağlamaktadır.
* Docker LXC bağımlıllığından kurtularak kendi bünyesinde libcontainer oluşturmuştur. Bunun amacı Docker'ın daha hızlı geliştirilebilmesidir.

# Ne için kullanılır?
* Benim makinamda çalışıyor başka makinada çalışmıyor sorunu çözümüdür. Aynı image Prod, test ve dev ortamlarında kullanılabilir. platform farklılığından kaynaklanan problemler aynı platforma sahip olarak giderilmiş olur.
* Geliştirme ortamını standardize eder. **docker compose up** ile geliştirici ortamını hazırlar.
* **Devops**, Test ve entegrasyon ortamı kurulumlarını kolaylaştırır. var olan CI (continuous integration) bakımının yapılmasını pipeline oluşturarak kolaylaştırmaktadır.
* **Microservis **mimarisi için ortamı kolay ve hızlı bir şekilde kullanıma hazırlar. kullanım oranları artan servislerin genişletilebilmesi veya kullanılmayan node'ların hızlı bir şekilde kapatılmasını sağlar. Microservis de olduğu gibi docker da her uygulama tek bir container içerisinde çalıştığı için uyumludurlar.
* Gittikçe artan **cloud **gereksinimlerine cevap vermek.
* özellikle **PaaS **sağlayıcılarından biri olan Solomon DotCloud, Linux Container (LXC) kulllanarak daha az maliyetli, daha performanslı ve daha az down time bir hizmet sunmak için kullanılır.
* Container teknolojisi, Hypervisor teknolojisine göre sanallaştırma için gerekli disk alanından önemli tasarruf sağlar.
* * Hypervisor ile 7GB disk alanı, 2GB RAM ve 1 core gerekiyorsa. 20 adet sanal sunucu için bu isterleri 20 ile çarpmak gerekir. Bu ihtiyaçların tamamı sadece işletim sistemi için kullanılacaktır. Bunun yerine LXC gibi bir container kullanırsak tüm containerler sadece 7GB disk alanı, 2GB RAM ve 1 core kullanması yeterli olacaktır.
* * Hypervisorler ile sanallaştırmada her işletim sistemi için ayrı ayrı bakım güncelleme ve güvenlik yamalarının yapılması gerekirken. Container kullanılarak yapılan sanallaştırmada sadece bir işletim sistemi bakımı yeterli olacaktır. 
* Bir web server, bir app server birde database server olduğunu düşünelim. docker bu 3 bileşenin tek bir container içine konulması yerine ayrı ayrı containerlarda çalıştırılmasını önermektedir.
* * ayrı ayrı containerlarda çalışan bileşenler gerektiği durumlarda teker teker genişletilebilir. web server isteklerini karşılamaz duruma gelirse web server'ı koyduğumuz container'ı çoğaltarak gerekli işlem gücünü sağlamış oluruz. 
* * microservis mimarisini de desteklemektedir. "do one thing and do it well"
* Multitenant sistemlerde tenancy mantığını uygulama seviyesinden çıkarmayı sağlar.
# Mimari
* Docker temel 2 parçadan oluşmaktadır. 1.si Linux kernel'a direkt iletişim sağlayan docker daemon, 2.si bu daemon motor ile iletişim kurmamıza olanak sağlayan Docker CLI(command line interface)
* Docker Deamon ve Docker CLI linux üzerinde direkt olarak çalışabilmektedir. 
* Windows ve Mac OS üzerinde ise Docker CLI çalışmaktadır. Docker Daemon ise bu işletim sistemlerinde Hypervisor, VMware, virtualbox, Hyperkit, Hyper-V yardımı ile linux üzerinde çalışmaktadır.
* Docker CLI ve Docker Daemon TCP ile haberleşmektedirler. DockerCLI dan verilen komutlar TCP ile Engine iletilmekte ve işlenip cevaplanmaktadır. Bu sayede windows ve macos işletim sistemleride docker çalışabilemektedir. Docker CLI ve Docker Daemon Linux işletim isteminde aynı makina üzerinde olduğundan daha hızlı çalışmaktadır.
* Windows ve Mac Os mimarisi ise Docker CLI -> Docker Host (Linux VM) -> Docker Daemon şeklindedir.

# Terimler
## Container
* Docker Daemon tarafından Linux çekirdeği içerisinde birbirinden izole olarak çalışan processlerin herbiridir.
* Sanal sunucu üzerindeki çalışan her bir işletim sisteminin karşılığı Docker containerdır.
* Container milisaniyeler içerisinde PAUSE, STOP, RESTART  edilebilir.
## Image ve Dockerfile
* Docker Daemon ile çalıştırılacak containerların baz alacağı işletim sistemi, image, dosya sistemi yapısı ve içerisindeki dosyaları çalıştıracak programları belirleyen dosyadır. 
* Dockerfile ile belirlenen bir binary dosyadır.
* Containerların iskeletini oluşturmaktadır. Her image bir Dockerfile ile tanımlanmalıdır.
* Dockerfile içerisinde image'ın hangi image'ı miras aldığı, hangi dosyaları içerdiği ve uygulamayı hangi parametrelerle çalıştıracağı açık açık belirtilir. 
## Docker Daemon (Docker Engine)
* Hypervisor'un tam olarak karşılığıdır. Linux kernel'inde bulunan LXC'nin yerini almıştır. 
* Containerların image'larda tanımlandığı şekilde birbirinden izole şekilde çalışması için ortamı sağlamaktadır.
* Containerların yaşam döngüsü, dosya sistemi gibi işlemleri işletim sistemine yakın seviyelerde verilen CPU ve RAM sınırlamalarına göre halleden bölmdür.
## Docker CLI (Command-Line Interface) - Docker İstemcisi
* Kullanıcının Docker Daemon ile iletişim kurabilmesi için gerekli komut setini sağlamaktadır.
* Registery'den yeni image indirilmesi, image'den yeni bir container ayağa kaldırılması, çalışan container'ın durdurulması, yeniden başlatılması, container'lara işlemci ve RAM sınırlarının atanması gibi komutları kullanıcıdan alarak Docker Daemon iletmesinden sorumludur. 
## Docker Registery 
* Docker Image'ları cloud üzerinde tutmanın bir yoludur.
* DockerHub'da image'lar ücretsiz ve sınırsız indirilebilir. Açık veya kapalı kaynaklı image'lar yüklenebilir.
* Container'lar Image'lardan oluşturulur. Image'lar ise Docker Registery üzerinde tutulur. 
* Örneğin: Ubuntu üreticisi Canonical dockerhub'da officail repository'lerde tutmakta ve ubuntu versiyonlarını bu repository üzerinde yayınlamaktadır. Ubuntu image kullanarak bir container oluşturmak isteyenler direk bu image kullanabilirler. 
## Docker Repository
* Bir grup Image oluşturulduğu yapılardır. 
* Bir repository üzerindeki değişik image'lar taglenerek farklı versiyonlar yönetilebilir. 
# Uygulama
