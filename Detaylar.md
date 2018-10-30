**Derlenen** bir kaynak kod yorumlananlar gibi yavaş çalışmaz; elinizdeki işlemcinin kapasitesini daha iyi kullanır, daha hızlı ve temiz bir iş çıkartır. Ayrıca yorumlanan diller için bir yorumlayıcı yazılım yüklü olmalıdır aksi halde calistirilamazlar. Java ve .Net gibi platformlar ise ilgili çalışma ortamının (virtual machine/runtime) yüklü olmasına ihtiyaç duyarlar. Güncel bir JRE kurulumunun diskte ne kadar yer kapladığını inceleyebilirsiniz.

**Soyutlama katmanları** bilgisayarda ve yazılımlarda sıkça kullanılırlar. Bir birimden bir iş yapmasını beklediğinizi hayal edin fakat bu iş dışında başka hiç bir şeyi ondan beklemiyorsunuz. Kendi işini yapıyor ama bunu en güzel şekilde yapma noktasında değil belki de hiç bu noktaya erişemeyecek. Siz de bu katmanı alıp çözümünüz içinde kullanıyorsunuz ve yeni bir şey üretiyorsunuz. Sizin ürettiğiniz değer ne ise onu da başka birisi alıp kendi ihtiyacı için kullanıyor. Yazılım mühendisliğinde bu yaklaşımlar genelde hızlı çözüme ulaşmak veya hızlı ürün çıkarmak amacıyla tercih ediliyor. Sonuca hızlı bir biçimde varıyorsunuz ama elinizde her biri aslında doğru sonuçlar verse de işini çok da temiz ve hızlı yapmayan üst üste veya yan yana çok fazla modülden oluşan, çok fazla yer kaplayan ve aslında oldukça yavaş çalışan belki tüm bunlar çöpe atılsa ve sıfırdan tasarlansa ve geliştirilse çok daha temiz ve hızlı bir çözümün geliştirilebileceği kocaman bir bağımlılıklar yumağı ile iş yapıldığını görüyorsunuz.

Amaç **hızlı ürün çıkarmak** ise üst paragrafta anlatılanlar bir yere kadar katlanılabilir oluyor. Görünen o ki sektör bunu kabullenmiş. Fakat benim için böyle bir kaygı söz konusu değil. Dolayısıyla siz de bazen bir yazılımı hakkında pek çok kez "bunu daha iyi yapabilirlerdi" diye hayıflanmışsanız ne anlatmak istediğimi daha iyi anlıyorsunuz. Konuyu toparlayacak olursak hem yeni şeyler öğrenmek/yeni problemleri çözmek hem de az önce bahsettiğim sıkıntılardan uzak kalmak amacıyla, **yavaş ürün çıkarmayı** tercih edeceğim. Derleyicinin üreteceği çalıştırılabilir dosya hem kendi içindeki optimasyonlarına önem verilmiş olmalı hem de Linux sistem çağrıları dışında işletim sistemindeki hiç bir kütüphane dosyasından bir fonksiyonu kullanmamalı. O zaman her şeyi sen sıfırdan mı geliştireceksin dediğinizi duyar gibiyim. Cevabım : Evet!

(Tek başıma) **Tüm işletim sistemlerini ve işlemci mimarilerini** destekleyen bir derleyici geliştirmem mümkün değil. Masaüstü ortamım olan Linux işletim sistemini ve x86-64 işlemci mimarisini tercih edeceğim. Bunun dışında gelecekte arm64 işlemci mimarisini de desteklemek istiyorum. Bu mimari her geçen gün çok daha hızlı ve yaygın hale gelmekte. Bugün sahip olduğum cep telefonumda bile 2Ghz 8 çekirdekli bir arm64 işlemci bulunmakta olduğu düşünüldüğünde gelecekte masaüstü ve sunucu piyasasında x86 ile rekabet edeceği öngörülmektedir.





Optimizasyonlara önem verilen,

Kendi kaynak kodunu derleyebilene kadar JAVA ile geliştirilecek olan,

Nasıl geliştirildiği ile ilgili dökümantasyonu tutulan,

Diğer detayları zamanı geldiğinde karar verilecek olan,

Açık kaynak kodlu bir programlama dili projesi.


