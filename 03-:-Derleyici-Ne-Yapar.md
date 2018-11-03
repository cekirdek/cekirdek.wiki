**Derleyici nedir?**

Bir programlama dilinde yazılmış olan kaynak kodları bilgisayarın anladığı makina koduna çeviren programlardır. Programlama dilleri insanlar için anlaşılır olan ifadelerdir. Yazılım geliştirici programlama dili ve derleyici vasıtasıyla aslında islemci ile konuşur. Derleyicinin çıktısı olan çalıştırılabilir dosya işlemcinin anlayacağı makina kodunu ve işletim sisteminin anlayacağı (muhatap olduğu) sistem çağrılarını içerir. Bazen de başkalarının geliştirmiş olduğu kütüphanelerden fonksiyonlar çağırabilir.

**Derleme aşamaları nelerdir?**

Kaynak kod dosyaları okunur. Tek tek karakterler olarak değerlendirilmeye başlanır ve programlama dili için anlamı olan en küçük birimlere (tokens) dönüştürülür. (Lexical analyzer) Sonrasında bu birimler konuşma dilimizdeki cümlelerde olduğu gibi birimlerin birlikteliginden ortaya çıkan anlamlı cümlecikler olarak değerlendirmeye alınırlar. (Syntax analyzer) Programlama dili için gerekli ise az önce ifade ettigim cumleciklerin birlikteliklerinden oluşan yapılar da ayrıca değerlendirmeye alınabilir.

Yukarıda bahsettiğimiz değerlendirmeler sonucunda varsa hatalar veya uyarılar görüntülenir. Analizlerin sonucunda derleyicinin kendi anladığı ara bir dilde ifade edilen basit komutlar üretilmiş olur. (İntermediate code)

Bu aşamadan sonra komutlar üstünde belirli analizler yapılarak optimizasyonlar gerçekleştirilir. Örneğin komutların çalışma sıraları değiştirilebilir. Kullanılmayan, sonunda işe yaramayacak olan komutlar silinir. Sabit veriler üstünde yapılması istenen işlemler çalışma zamanı öncesinde derleme aşamasında yapilabilir vs... (Code optimizer)

Optimizasyonlar sonrasında elde ettiğimiz komutlar artık istenen makina dili komutlarına cevirilmeye hazırdır. Komutlar tek tek işlenerek makina diline çevrilir ve bir çıktı dosyasına yazılır. Bu aşamaya kısaca kod üretim aşaması diyebiliriz. (Code generator)

Artık derleme işi bitmiştir fakat çalıştırılabilir dosyamızı elde etmek için bir aşamaya daha ihtiyaç vardır. Bu son aşamada makina dilindeki dosyamiz bu tipte başka dosyalara ihtiyacı varsa onlarla ve kullandığı kütüphane çağrıları da dikkate alınarak bir tür bağlama işlemine tabi tutulur. Sonrasında da işletim sisteminin anlayacağı formatta paketlenir. Bu aşamaya kısaca bağlama aşaması diyebiliriz. (Linker)

**Biz neyi nasıl yapacağız?**

Zamanla programlama dilinin yapısı yavaş yavaş ortaya çıkacak. En başta tüm dili tasarlamak yerine ihtiyaç olduğunda ilgili özellik için dilin tasarımına ve geliştirmesine yoğunlaşılacak. Diğer taraftan ise dil ile birlikte gelen ve yazılım geliştiriciye sunulan fonksiyonlar geliştirilecek. Örneğin dil ile birlikte dosyaya yazma ile ilgili bir fonksiyon sunulması gerekiyorsa bu fonksiyonu gerçekleştirmek için işletim sistemi çağrılarına gerek varsa bunlar incelenecek, assembly ile geliştirme yapılması gerekiyorsa onlar yapılacak, assembly zorunlu değilse dilin kendisi ile geliştirmeler yapılacak. Diğer programlama dillerinde çoğu zaman kütüphaneler dilin kendisi ile geliştirildiği için işlemci mimarisinin tüm gücünü kullanamamaktadır.

Yukarıda belirttiğimiz derleme aşamalarının çoğunluğu geliştirilecek. Özellikle optimizasyonlara daha çok yoğunlaşılacak. Optimizasyon sonrası kod üretim aşamasında makina kodu üretmek yerine benim için daha kolay olan assembly kod üretimi yapılacak. Sonrasında üretilen assembly kodu GNU'nun assembly yorumlayıcısı (gas assembler) ile makina koduna çevrilecek. Son olarak da GNU'nun bağlayıcı yazılımı ile (gnu ld linker) çalıştırılabilir dosyamız üretilmiş olacak.

Sadece x86-64 mimarisini desteklemeyi düşünseydim daha aşına olduğum nasm assembly yorumlayıcısını kullanabilirdim fakat gelecekte arm64 mimarisi de düşünüldüğü için GNU'nun assembly yorumlayıcısını kullanmak en doğrusu.

Çalıştırılabilir dosyamız sadece makina dili ve Linux sistem çağrılarını içereceği için (yani bağımlılıkları olmayacağı için) oldukça hızlı ve uygulama alanları oldukça geniş olacaktır.