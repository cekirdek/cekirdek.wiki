- Kaynak kodlar tek bir dosyaya kaydedilsin.
- main gibi bir başlangıç fonksiyonuna gerek olmasın, yazılanlar sırayla isletilsin.
- Değişkenlere atamalar < veya > karakteri ile gösterdiği yöne doğru yapılsın. (Çoğu programlama dilinde atama için = karakteri tercih edilir)
- Değişken tipleri değişken isminden sonra : karakteri sonrasında yazılır. 32 bit işaretli tamsayı için tip i32 dir.
- Değişken tanımlanırken tipi atanacak olan değer ile birlikte geliyorsa <: veya :> atama operatörleri kullanılır.
- Satır sonunda ; kullanmak zorunlu olmasın. Yeni satıra geçmek de ; kullanmak gibidir.
- Şimdilik sadece 32 bit işaretli sayısal (i32) tipte değişkenler tanimlanabilsin.
- Sadece toplama, çıkarma, çarpma ve tamsayilarda bölme işlemlerine destek verilsin.
- Değişkenin 16'lik sayı sistemindeki gösterimi ile ekrana basilabilsin.
- Kaynak kodların içine açıklama satırları yazilabilsin.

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

> sayi1.println; 'bu bir açıklama satiridir

> sayi1.println; ''bu da satır içi açıklama ifadesidir'' sayi2.println;
