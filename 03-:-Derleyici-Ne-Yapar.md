Derleyici nedir?

Bir programlama dilinde yazılmış olan kaynak kodları bilgisayarın anladığı makina koduna çeviren programlardır. Programlama dilleri insanlar için anlaşılır olan ifadelerdir. Yazılım geliştirici programlama dili ve derleyici vasıtasıyla aslında islemci ile konuşur. Derleyicinin çıktısı olan çalıştırılabilir dosya işlemcinin anlayacağı makina kodunu ve işletim sisteminin anlayacağı (muhatap olduğu) sistem çağrılarını içerir. Bazen de başkalarının geliştirmiş olduğu kütüphanelerden dilediği fonksiyonları çağırabilir.

Derleme aşamaları nelerdir?

Kaynak kod dosyaları okunur. Tek tek karakterler olarak değerlendirilmeye başlanır ve programlama dili için anlamı olan en küçük birimlere dönüştürülür. (Lexical analyzer) Sonrasında bu birimler (tokens) konuşma dilimizdeki cümlelerde olduğu gibi birimlerin birlikteliginden ortaya çıkan anlamlı dizilimler olarak değerlendirmeye alınırlar. (Dünyaca analyzer) Programlama dili için gerekli ise az önce ifade ettigim cumleciklerin birlikteliklerinden oluşan yapılar da değerlendirmeye alınabilir.

Yukarıda bahsettiğimiz değerlendirmeler sonucunda varsa hatalar veya uyarılar görüntülenir. Eğer devam etmek için bir engel yoksa analizlerin sonucunda derleyicinin kendi anladığı ara bir dilde ifade edilen komutlar üretilmiş olur. (İntermediate code)

Bu aşamadan sonra bu komutlar üstünde belirli analizler yapılarak optimizasyonlar gerçekleştirilir. Örneğin komutların çalışma sıraları değiştirilebilir. Kullanılmayan, sonunda işe yaramayacak olan komutlar silinir. Sabit veriler üstünde yapılması istenen işlemler çalışma zamanı öncesinde derleme aşamasında yapilabilir vs... (Code optimizer)

Optimizasyonlar sonrasında elde ettiğimiz komutlar artık istenen makina dili komutlarına cevirilmeye hazırdır. Komutlar tek tek işlenerek makina diline çevrilir ve bir çıktı dosyasına yazılır. (Code generator)

Şu aşamada derleyicinin işi bitmiştir fakat çalıştırılabilir dosyanızı elde etmek için bir aşamaya daha ihtiyaç vardır. Bu son asamada makina dilindeki dosyamiz bu tipte başka dosyalara ihtiyacı varsa onlarla ve kullandığı kütüphane çağrıları dikkate alınarak bir tür bağlama işlemine tabi tutulur ve işletim sisteminin anlayacağı formatta paketlenir. (Linker)





