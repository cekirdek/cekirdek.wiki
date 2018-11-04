**İlk Karar Verilen Özellikler :**

- Kaynak kodlar tek bir dosyaya UTF-8 formatta kaydedilsin.
- main gibi bir başlangıç fonksiyonuna gerek olmasın, yazılanlar sırayla işletilsin.
- Değişkenlere atamalar < veya > karakteri ile gösterilen yöne doğru yapılsın. (Çoğu programlama dilinde atama için = karakteri tercih edilir)
- Değişken tipleri değişken isminden sonra belirtilir. İsim ile tip : karakteri ile ayrılır. 32 bit işaretli tamsayı için tip i32 dir.
- Değişken tanımlanırken değişkenin tipi atanacak olan değer ile birlikte geliyorsa <: veya :> atama operatörleri kullanılır.
- Değişkenlere tanımlandığı anda ilk değerleri atanır.
- Değişken isimlerinde Türkçe karakterler de kullanılabisin.
- Programlama dilinin cümlecikleri ; karakteri ile sonlandırılır. Cümlecikten sonra yeni satıra geçiliyorsa ; kullanılmayabilir.
- Şimdilik sadece 32 bit işaretli sayısal tipte (i32) değişkenler tanımlanabilsin.
- Sadece toplama, çıkarma, çarpma ve tamsayılarda bölme işlemlerine destek verilsin.
- Değişkenin içeriği ekrana basılabilsin. (Şimdilik 16'lık tabanda)
- Kaynak kodların içine açıklama satırları yazılabilsin.

Örnek kodlar :

> sayi1 : i32 < 123750

> sayi2 <: 123750

> 340777 > sayi1 : i32

> 340777 :> sayi2

> sayi1 + sayi2 :> sayi3

> sayi1 - sayi2 :> sayi3

> sayi1 * sayi2 :> sayi3

> sayi1 // sayi2 :> sayi3

> sayi1.println; sayi2.println

> sayi1.println; 'bu bir açıklama satırıdır

> sayi1.println; ''bu da satır içi açıklama ifadesidir'' sayi2.println;
