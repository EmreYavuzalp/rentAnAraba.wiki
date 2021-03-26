1.Giriş

1.1 Amaç

Amacımız araba kiralama hizmeti sunmak isteyen kobilere ve galerilere bir program sağlamak, ve müşterilerine de bir arayüzle araba kiralamayı sağlamaktır.

1.2 Belge Kuralları

Bu belge, IEEE Sistem Gereksinimleri Spesifikasyon Dökümanı Şablonu baz alınarak oluşturulmuştur.


1.3 Hedef Kitlesi ve Okuma Önerileri

    • Araba kiralamak isteyen müşteriler
      
    • Araba kiralama üzerine iş yapan kobiler ve iş yerleri
      
    • Programı daha da geliştirmek isteyen programcılar, işbu program açık kaynaklıdır, istedikleri gibi geliştirebilirler.

1.4 Ürün Kapsamı

İşbu program, bir admin, bir de müşteri veya kullanıcı girişine sahiptir. Admin, kendi paneline kullanıcı adıyla giriş yapıp, istediği araç bilgilerini ve fiyatını da girebilmelidir. Öbür taraftan, kullanıcı ise kayıt olup, istediği bilgilerle adminin girdiği araçları seçip kiralayabilmektedir. .NET Windows forms kullanarak yazılmış ve MS-SQL ile veritabanı bağlantısı yapılmıştır. 


1.5 Kaynaklar

Bişeyler.



2.0 Genel Açıklamalar



2.1 Ürün Perspektifi

rentAnAraba, araba kiralamak isteyen veya bir araba kiralama servisi oluşturmak isteyen girişimciler ve işverenlerin, kobilerin kullanımına açıktır. Admin kullanıcısı karını denetleyebilir, araba verisini girebilir ve istediği fiyatı girebilmektedir. Kiralanmış araçları görüntüleyebilmektedir. Müşteri ise boşta olan araçları görüntüleyebilmekte, istediği süre boyunca arabaları kiralayabilmektedir. Şu an için sadece windows üzerinde çalışmakta olup, açık kaynaklı bir programdır. 




2.2 Ürün fonksiyonları

Yeni üyelik oluşturma: Kullanıcı yeni bir üyelik oluşturabilmektedir.

Üyelikle giriş yapma: Kullanıcı bu üyelikle giriş yapabilmektedir.

Seçilen arabayı kiralama ve toplam ödenecek tutarı görüntüleme: Kullanıcı boşta olan arabaları görüntüleyip, seçip toplam ödeyeceği miktarı görebilmektedir.

Kiralanan araçları görüntüleme: Admin kendi kullanıcı adı ve şifresiyle portföyde kiralanmış araçlarını görüntüleyebilmektedir.

Karları görüntüleme: Admin, kendi kar grafiklerini yine aynı panelden görüntüleyebilmektedir. 


2.3 Kullanıcı Sınıfları ve Karakteristikleri

    • rentAnAraba’yı, araba kiralamak isteyen müşteriler ve kiralama servisi yapan kurumlar kullanabilirler.
      
    • Projedeki hataları düzeltmek isteyen kullanıcılar da bu programı kullanabilirler.

2.4 İşletim Ortamı
    • Windows 10
    • Windows XP
    • Windows 7
    • Windows 8.1


2.5 Tasarım ve Uygulama Kısıtlamaları

rentAnAraba, C# üzerinde Windows forms üzerinde geliştirilmiştir ve sadece windows ta çalışmaktadır. SQL server DB den faydalanmaktadır. C# ve .NET kullanıldığından, henüz Linux bazlı sistemlerde çalışmayabilir.

2.6 Kullanıcı Belgeleri






2.7 Tahminler ve Gereksinimler

rentAnAraba, C# ve .NET 5.0 kullanmaktadır, dolayısıyla Windows 7 öncesi sistemlerde çalışmayabilmektedir, bu, tarafımızca garanti edilmemektedir.

3. Harici Arayüz Gereksinimleri


3.1 Kullanıcı Arayüzleri

1. rentAnAraba’nın karşılama ekranı(kayıt ekranı):

























2. rentAnAraba’nın kullanıcı giriş ekranı:

























3. Admin paneli ekranı:
















4. Kullanıcı panel ekranı:




3.2 Donanım Arayüzleri

rentAnAraba’nın sistem gereksinimleri, 256 Mhz CPU ve64 MB RAM dir. 

 
3.3 Yazılım Arayüzleri

rentAnAraba, halihazırda bulunan bir MS-SQL ile ilişkilendirilip kullanılabilir.

3.4 Komünikasyon Arayüzleri

rentAnAraba, araba kiralayabilmek ve kiralamak için internet gerektirir.,




4.Sistem Özellikleri

Bu kısım, rentAnAraba’nın özelliklerinden bahsetmektedir.

4.1 Üyelik Oluşturma

Müşteriler, ad, soyad, kullanıcı adı ve şifre belirleyerek üyelik oluşturup, daha sonra kullanıcı adı ve şifreyle giriş yapabilirler.

4.2 Giriş Yapma

Müşteriler veya adminler, kendilerinin sahip olduğu kullanıcı adı ve şifreyle giriş yapabilirler. Adminler farklı bir panele, müşteriler ise farklı bir panele sahiptirler.

4.3 Admin Paneli

Kobiler, direkt olarak bu panelden veritabanına arabaları ve onlara karşılık gelen fiyatlarını yükleyebilmektedirler. Kar durumlarını kontrol edebilmektedirler(bu kısım sonraki sürümde eklenecektir).

ArabaID leri otomatik olarak verilip, 1 den başlayıp 1 er birer artmaktadır. İstenilirse bu değiştirilebilir. KiraID değeri ise, userID ve arabaID lerinin birleşiminden oluşmaktadır.


4.4 Kullanıcı Paneli

Müşteriler, burada veritabanındaki mevcut araçları ve fiyatlarını görüntüleyip, aracı kaç gün kiralamak istediklerini girip, kiralayabilmektedirler. Ne kadar ücret ödeyecekleri belirtilmektedir. Daha sonra birtakım 3D secure sistemleriyle, banka ve kredi kartı ödeme sistemini buraya implement etmeyi düşünmekteyiz.


5.0 Diğer Fonksiyonel Olmayan Gereksinimler

5.1 Performans Gereksinimleri

500 Mhz, ve 8 MB ram gereklidir.



5.2 Veri Güvenliği Gereksinimleri

Henüz bir güncelleştirme programımız bulunmamaktadır. 


5.3 Güvenlik Gereksinimleri

Herhangi bir izin gerekmemektedir.

5.4 Yazılım Kalitesi Nitelikleri

Oldukça basit bir program olduğundan, herhangi bir yetkinlik seviyesi gerektirmemektedir. Fakat ileride özellikle admin tarafında, grafiksel arayüzlerde iyileştirme yapılacağından, admin kullanıcısının yeterli bir muhasebe ve grafik okuma bilgisine sahip olması gerekeceği açıktır.
