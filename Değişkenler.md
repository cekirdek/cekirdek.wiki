Değişken belirli bir tipdeki veriyi ifade eden isimlerdir. İsim ve veri tipinden oluşurlar. Değişkenler tanımlandıkları zaman ilk değerleri de atanmak zorundadır. Değişken ismi ile değişken tipi `:` karakteri ile ayrılır. Atamalar ise `<` veya `>` sembolü ile yapılır. Sembolün gösterdiği yön atamanın yapıldığı yöndür.

Aşağıdaki iki komut aynı şeyi ifade eder :  
`sayı1 : i64 < 27;`  
`27 > sayı1 : i64;`

Yukarıdaki `i64` ifadesi işaretli 64 bit tamsayıyı ifade eden veri tipinin ismidir. Sayılar varsayılan olarak 64 bit kabul edildiği için veri tipini sayı ile birlikte de atayabiliriz. Örneğin :  
`sayı1 <: 27;`  
`27 :> sayı1;`

Tanımlı bir değişkene aşağıdaki örneklerdeki gibi atama yapılabilir :  
`sayı1 > sayı2;`  
`133 > sayı2;`

Değişkenlerin tüm karakterleri '_', küçük harf, büyük harf ve sayılardan oluşabilir. Aşağıdaki değişken isimleri uygundur :  
`_sayı`  
`sayı`  
`Sayı`  
`1sayı`  
`sayı9`
