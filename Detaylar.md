**Derlenen** bir kaynak kod yorumlananlar gibi yavaş çalışmaz; elinizdeki işlemcinin kapasitesini daha iyi kullanır, daha hızlı ve temiz bir iş çıkartır. Ayrıca yorumlanan diller için bir yorumlayıcı yazılım yüklü olmalıdır aksi halde calistirilamazlar. Java ve .Net gibi platformlar ise ilgili çalışma ortamının (virtual machine/runtime) yüklü olmasına ihtiyaç duyarlar. Güncel bir JRE kurulumunun diskte ne kadar yer kapladığını inceleyebilirsiniz.

**Soyutlama katmanları** bilgisayarda ve yazılımlarda sıkça kullanılırlar. Bir birimden bir iş yapmasını beklediğinizi hayal edin fakat bu iş dışında başka hiç bir şeyi ondan beklemiyorsunuz. Kendi işini yapıyor ama bunu en güzel şekilde yapma noktasında değil belki de hiç bu noktaya erişemeyecek. Siz de bu katmanı alıp çözümünüz içinde kullanıyorsunuz ve yeni bir şey üretiyorsunuz. Sizin ürettiğiniz değer ne ise onu da başka birisi alıp kendi ihtiyacı için kullanıyor. Yazılım mühendisliğinde bu yaklaşımlar genelde hızlı çözüme ulaşmak veya hızlı ürün çıkarmak amacıyla tercih ediliyor. Sonuca hızlı bir biçimde varıyorsunuz ama elinizde her biri aslında doğru sonuçlar verse de işini çok da temiz ve hızlı yapmayan üst üste veya yan yana çok fazla modülden oluşan, çok fazla yer kaplayan ve aslında oldukça yavaş çalışan belki tüm bunlar çöpe atılsa ve sıfırdan tasarlansa ve geliştirilse çok daha temiz ve hızlı bir çözümün geliştirilebileceği kocaman bir bağımlılıklar yumağı ile iş yapıldığını görüyorsunuz.

Amaç **hızlı ürün çıkarmak** ise üst paragrafta anlatılanlar bir yere kadar katlanılabilir oluyor. Görünen o ki sektör bunu kabullenmiş. Fakat benim için böyle bir kaygı söz konusu değil. Dolayısıyla siz de bazen bir yazılımı hakkında pek çok kez "bunu daha iyi yapabilirlerdi" diye hayıflanmışsanız ne anlatmak istediğimi daha iyi anlıyorsunuz. Konuyu toparlayacak olursak hem yeni şeyler öğrenmek/yeni problemleri çözmek hem de az önce bahsettiğim sıkıntılardan uzak kalmak amacıyla, **yavaş ürün çıkarmayı** tercih edeceğim. Derleyicinin üreteceği çalıştırılabilir dosya hem kendi içindeki optimasyonlarına önem verilmiş olmalı hem de Linux sistem çağrıları dışında işletim sistemindeki hiç bir kütüphane dosyasından bir fonksiyonu kullanmamalı. O zaman her şeyi sen sıfırdan mı geliştireceksin dediğinizi duyar gibiyim. Cevabım : Evet!

(Tek başıma) **Tüm işletim sistemlerini ve işlemci mimarilerini** destekleyen bir derleyici geliştirmem mümkün değil. Masaüstü ortamım olan Linux işletim sistemini ve x86-64 işlemci mimarisini tercih edeceğim. Bunun dışında gelecekte arm64 işlemci mimarisini de desteklemek istiyorum. Bu mimari her geçen gün çok daha hızlı ve yaygın hale gelmekte. Bugün sahip olduğum cep telefonumda bile 2Ghz 8 çekirdekli bir arm64 işlemci bulunmakta olduğu düşünüldüğünde gelecekte masaüstü ve sunucu piyasasında x86 ile rekabet edeceği öngörülmektedir.

**Optimizasyonlar** yeterli seviyede yapılmadığı veya önemsenmediği için neredeyse tüm uygulamalar mümkün olandan çok ama çok daha kötü şartlarda çalışmaktadırlar. Bu çoğunlukla hız olarak karşımıza çıkıyor, kimi zaman da aşırı bellek kullanımı ile sonlaniyor. Problemin en kotu tarafı ise konuya dair işlemci, assembly programlama dili ve algoritmalar seviyesinde bakan birisi değilseniz konu ile ilgili hiç farkındalığınız olmayabiliyor. İnsanları aldatan şey ise şu anda benim bilgisayarımda oldukça iyi çalışıyor diye düşünmeleri. Eger uygulamayı sadece iki kat hızlı çalıştırsanız uygulama uçuyor diyecekler...

**Optimizasyon** pek çok noktada gerekli olabilmekte. İlk olarak probleme ait çözümü yansıtan algoritmaya değinmek zorundayız. Algoritmanız kötü ise diğer şeyler ne kadar yerli yerinde de olsa yazılımınız kötü çalışacaktir. İlk duzeltme algoritmada yapılmalıdır. Algoritmanız dışında küçük de olsa kötü yazılmış bir kod parçası sizi her zaman sıkıntıya sokabilir. İlgili küçük dokunuşu yapmalısınız. Bunun dışında kötü bir yazılım tasarımı yapmissinizdir ve yazılım zaten kendisinde olan bir veriyi hiç gerek yokken çok kez başka bir kaynaktan kendisine çekiyor olabilir. Bu durumda işleyişi degistirirsiniz. Tüm bu değindiğim konular yazılımı geliştiren kişinin düzeltmesi gereken problemlerdir.

İşleri zamanla geri dönüşü zor bir biçimde artarak kotulestiren şey ise yazılımın kullandığı kütüphanelerde var olan problemli (optimizasyon gerektiren) kisimlardir. Buralara kütüphaneyi kullanan geliştiricinin dokunup düzeltmesi pratik manada çok zordur. İşin daha kötü tarafı ilgili kütüphanenin çok sayıda başka kütüphanelere de bağımlı olabilmesidir.

Konunun bir başka tarafı ise programlama dili ile ilgili optimizasyon eksikleridir. Derleyici assembly seviyesinde çıktı üretirken bazı kısımlara yeterince dikkat etmediği için kötü bir kod üretiyor olabilir. Derleyici dışında programlama dili ile ilgili en başta karar verilen unsurlar sizi yavaş kılıyor olabilir. Bunlar dışında programlama dilinin size standart olarak sunduğu fonksiyonlar, bunlara ait kütüphaneler yeterince optimize edilmemiş olabilir. Tüm bunlar yavaş ve kötü bir uygulamanın nedenleridir.

Optimizasyonlar sadece (işlemci üstündeki) hız için gereklidir diyemeyiz. Bazen bellek kötü kullanılıyor olabilir. Başka bir yerde gereksiz okuma veya yazmalar yapılıyor olabilir. Donanım kaynakları nerede israf edilebiliyorsa oralarda optimizasyon yapılabilir...

Çoğu **hızlı gelistiriciler** bir yerde sorun gördüklerinde optimizasyon yapmanin gerekli olduğunu düşünürler. Biz ise optimizasyonlari olmazsa olmaz olarak dusunecegiz. Böylece derleyici, kütüphaneleri ve derlenmiş dosyaların bilgisayarin kaynaklarını en iyi şekilde kullanmasini sağlayacağız. Acelemiz yok, israfı sevmeyiz, bir şey daha iyi yapilabilecekken kötü yapılmasına razı olmayız. Bugün geliştirilen bir uygulama yarın binlerce bilgisayarda belki milyonlarca saat çalışacak. Uygulama daha optimize olsaydı daha az enerji harcanacaktı, daha az kaynağa ihtiyaç duyulacakti. Geliştirici pratik olarak her noktaya dokunup oraları optimize edemeyebilir fakat bir programlama dili bu konuda çok güzel bir altyapı sunabilir.





Kendi kaynak kodunu derleyebilene kadar JAVA ile geliştirilecek olan,

Nasıl geliştirildiği ile ilgili dökümantasyonu tutulan,

Diğer detayları zamanı geldiğinde karar verilecek olan,

Açık kaynak kodlu bir programlama dili projesi.


