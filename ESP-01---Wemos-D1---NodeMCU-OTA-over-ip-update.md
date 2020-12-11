Resimlerde kod içerisinde yorumlarda anlaşıldığı üzere OTA ile ESP'ye kod yüklemek oldukça basit. 
İlk önce WiFi'ye bağlanmak için gerekli kütüphaneleri yüklüyoruz ki, zaten ESP kullanıyorsanız bunu büyük ihtimalle yapmışınızdır. 
Sonra OTA üzeri kod yükleyebilmek için ArduinoOTA kütüphanesini Arduino IDE içerisinden ekliyoruz. 
Bu kütüphane ile birlikte OTA için kullanabileceğimiz bir sürü yeni komut (fonksiyon) eklenmekte. 
Bize gerekli olanlar ise oldukça az.

Bu fonksiyonları void setup() { .. } içerisinde kurulum için herhangi bir yere yerleştirmemiz yeterli olacaktır

setHostname ile modeme bağlanıp ip numarası alan ESP'ye bir isim verebiliriz. BU şekilde bağlı olan ESP'leri birbirinden ayırt edebilmemiz kolay olur.
ArduinoOTA.setHostname("istediğiniz ismi verebilirsiniz");

setPassword ile WiFi ağınızda gözüken ESP'ye sizden başkasının kod yüklemesini engellemek için şifre verebilirsiniz. Bu size kalmış bir opsiyondur. 
ArduinoOTA.setPassword("sizin belirlediğiniz bir şifre");

begin ile OTA bekleme işlemini başlatıyoruz
ArduinoOTA.begin();

Setup içerisinde kurulumu yaptıktan sonra void loop() içerisinde sadece bir satır kod ile OTA üzeri gelen kodun aktüalize edilmesini sağlamış olacağız. 
ArduinoOTA.handle();

kodun diğer kısmı sizin ihtiyacınıza göre zaten yazmış oldunuz kesimlerdir. 
ESP'yi OTA üzeri update edebilmek için bu satırları kodumuza ekledikten sonra bir kez USB kablo ile ve bilindik üzeri port seçerek yüklemek ve kod yüklendikten sonra yeniden başlamasını sağlamak yeterli olacaktır. 
Artık Kod yüklemek için diğer fotoğraflarda tarif edildiği üzere COM port yerinden ip numarası ve Host Name'i gözüken ESP'yi seçip gönder tuşuna basmak yeterli olacaktır. 

![Kod ve tarifi](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/0%20kod.jpg)

Kodumuza gerekli kütüphane bağlantıları ve OTA komutlarını ekledikten sonra ilk yüklememizi USB bağlantısı ve COM Port seçerek yapıyoruz. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/1%20Upload%20Com%20port.jpg)

Sonra ESP'y, resetleyerek yada güç kaynağını kesip tekrar bağlayarak yeniden başlatıyoruz. 
ESP OTA üzeri kod beklemesi yanı sıra yazdığımız diğer işlemleri de yapacaktır.
Biz bu kısa kodda serial monitör üzerinden ip numarası ve kod içinde kendimizin belirlediği version numarasını göstermesini sağladık

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/2%20com%20upload%20sonras%C4%B1.jpg) 

Şimdi sıra geldi OTA üzeri yeni kod yüklemeye.
Şimdi bunu denemek için ESP'yi Bilgisayar USB bağlantısından söküp WiFi erişiminin olduğu herhangi bir yerde USB Şarj aletine yada bir PowerBank'a bağlayıp başlatıyoruz. Eğer ESP'niz daha sonra Vin üzerinden beslenecekse bu da sorun değil. Maksat OTA üzeri kod yüklerken bilgisayara bağlanmamış olması. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/10%20ESP01%20OTA%20PowerBankk.jpg)

Kodumuzda ufak bir değişiklik yaparak version numarasını değiştirelim. Siz kendi kodunuzda istediğiniz değişikliği yapabilirsiniz. 
Bunu yaptıktan sonra yüklemek için port seçimi yapmamız gerekecek. Eğer ESP başarılı bir şekilde WiFi'ye bağlanıp ip numarası aldıysa Port seçenekleri arasında ip numarası ve hostname olarak gözükecektir. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/3%20OTA%20ip%20port%20se%C3%A7imi.jpg)

Bilindik şekilde kodu yükle butonuna basınca kod derlenip WiFi üzerinden ESP'ye gönderilecek. Void loop() içerisindeki ArduinoOTA.handle(); komutu kodu ara belleğe alıp oradan kalıcı belleğe yükleyerek aktüalize işlemini gerçekleştirecektir. 
Eğer kod yüklemek için parola fonksiyonu eklediyseniz bir kereliğine sizden belirlediğiniz parola sorgulanacaktır 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/4%20parola.jpg)

Parola girildikten sonra WiFi üzerinden kod yükleme işlemi başlayacaktır. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/5%20upload%20OTA.jpg)

Kod yükleme işlemi tamamlandıktan sonra ESP yeniden başlayacak ve yeni kod ile yoluna devam edecektir. 
Peki değişiklik olmuş mu serial monütör üzerinden kontrol edebilecekmiyiz ? ESP'yi bu şekilde çalıştırdıktan sonra şöyle bir sorun ile karşılaşacağız. PC'ye bağlı olmadığı için serial monütör üzerinden serial.Print() ile yazılanları okumamız doğal olarak mümkün olmayacaktır. Onun için kodumuza kütüphaneler ile birlikte gelen Telnet Client ekledik. Örneğin Putty gibi uzaktan bağlanabileceğimiz bir program ile ip numarası yada hostname.local girerek ESP ile bağlantı kurabileceğiz. Bağlantıyı kurduktan sonra biraz önce değiştirdiğimiz version numarasının farklı olduğunu göreceğiz. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/7%20putty.jpg)
![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/9%20putty%20hostname.jpg)

Putty aracılığı ile Telnet bağlantısı ile bağlandıktan sonra ESP'mizde kodladığımız üzere bilgileri serial monitorde okuyormuşcasına takip edebileceğiz. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/8%20putty%20connected.jpg)

şimdilik buraya kadar. Telnet üzeri ESP'ye komut gönderme işlemini çözdükten sonra buraya ekleme yapacağım .
Takipte kalın !




 








