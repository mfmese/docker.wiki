# Nedir?
*  2013 yılında Solomon Hykes tarafından geliştirilmiştir. Yaptığı sunumda yanlışlıkla Hello world yerine Hello wowlrd sunumda yazdırmıştır.
* Dünyada en çok kullanılan yazılım container platformudur. 
* Linux kernel'e 2008 yılında eklenen Linux Container (LXC) üzerinde kurulu bir teknolojidir. LXC aynı işletim sistemi içerisinde birbirinden izole edilmiş bir biçide çalışan container sağlamaktadır.
* izole edilmesinin amacı container'ların güvenliğini aynı host üzerinde diğer container'lara karşı korumaktır.
* VMware, Xen, Hyper-V gibi sanallaştırma platformları fiziksel veya sanal bilgisayarlar üzerinde faklı işletim sistemleri kurulmasına olanak tanımaktadır. Fakat LXC gibi containerlar ortak işletim sistemini kullanmaktadırlar. 
* Docker LXC'nin zengin mirasının üzerine oluşturulmuştur. LXC de manuel olarak yapılan işlemleri ustaca paketleyerek standart hale getirmiştir. 

# Ne için kullanılır?
* Container teknolojisi, Hypervisor teknolojisine göre sanallaştırma için gerekli disk alanından önemli tasarruf sağlar.
* * Hypervisor ile 7GB disk alanı, 2GB RAM ve 1 core gerekiyorsa. 20 adet sanal sunucu için bu isterleri 20 ile çarpmak gerekir. Bu ihtiyaçların tamamı sadece işletim sistemi için kullanılacaktır. Bunun yerine LXC gibi bir container kullanırsak tüm containerler sadece 7GB disk alanı, 2GB RAM ve 1 core kullanması yeterli olacaktır.
* * Hypervisorler ile sanallaştırmada her işletim sistemi için ayrı ayrı bakım güncelleme ve güvenlik yamalarının yapılması gerekirken. Container kullanılarak yapılan sanallaştırmada sadece bir işletim sistemi bakımı yeterli olacaktır. 


# Terimler
## Image

# Uygulama
