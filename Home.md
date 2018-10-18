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
* Container teknolojisi, Hypervisor teknolojisine göre sanallaştırma için gerekli disk alanından önemli tasarruf sağlar.
* * Hypervisor ile 7GB disk alanı, 2GB RAM ve 1 core gerekiyorsa. 20 adet sanal sunucu için bu isterleri 20 ile çarpmak gerekir. Bu ihtiyaçların tamamı sadece işletim sistemi için kullanılacaktır. Bunun yerine LXC gibi bir container kullanırsak tüm containerler sadece 7GB disk alanı, 2GB RAM ve 1 core kullanması yeterli olacaktır.
* * Hypervisorler ile sanallaştırmada her işletim sistemi için ayrı ayrı bakım güncelleme ve güvenlik yamalarının yapılması gerekirken. Container kullanılarak yapılan sanallaştırmada sadece bir işletim sistemi bakımı yeterli olacaktır. 
* Bir web server, bir app server birde database server olduğunu düşünelim. docker bu 3 bileşenin tek bir container içine konulması yerine ayrı ayrı containerlarda çalıştırılmasını önermektedir.
* * ayrı ayrı containerlarda çalışan bileşenler gerektiği durumlarda teker teker genişletilebilir. web server isteklerini karşılamaz duruma gelirse web server'ı koyduğumuz container'ı çoğaltarak gerekli işlem gücünü sağlamış oluruz. 
* * microservis mimarisini de desteklemektedir. "do one thing and do it well"

# Mimari
* Docker temel 2 parçadan oluşmaktadır. 1.si Linux kernel'a direkt iletişim sağlayan docker daemon, 2.si bu daemon motor ile iletişim kurmamıza olanak sağlayan Docker CLI(command line interface)
* Docker Deamon ve Docker CLI linux üzerinde direkt olarak çalışabilmektedir. 
* Windows ve Mac OS üzerinde ise Docker CLI çalışmaktadır. Docker Daemon ise bu işletim sistemlerinde Hypervisor, VMware, virtualbox, Hyperkit, Hyper-V yardımı ile linux üzerinde çalışmaktadır.
* Docker CLI ve Docker Daemon TCP ile haberleşmektedirler. DockerCLI dan verilen komutlar TCP ile Engine iletilmekte ve işlenip cevaplanmaktadır. Bu sayede windows ve macos işletim sistemleride docker çalışabilemektedir. Docker CLI ve Docker Daemon Linux işletim isteminde aynı makina üzerinde olduğundan daha hızlı çalışmaktadır.
* Windows ve Mac Os mimarisi ise Docker CLI -> Docker Host (Linux VM) -> Docker Daemon şeklindedir.

# Terimler
## Image

# Uygulama
