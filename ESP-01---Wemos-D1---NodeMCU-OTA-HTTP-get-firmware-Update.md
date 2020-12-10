Cep telefonlarından alışkın olduğumuz bir olay, yeni bir firmware hazır olunca otomatik olarak cep telefonumuza indirilir, update yüklenir, ceptelefonu yeniden başlatılır ve yeni fonksiyonlar hazır olur, sorunlar giderilmiş olur. 
Arduino ve ESP'lerde biz bunu sıkça yapmak zorunda kalıyoruz. Kervan yolda dizilir misali başlıyoruz programlamaya ve değişiklikler kodladıkça takıyoruz PC'ye yüklüyoruz yeni kodu. ESP yanımızda olduğu müddetçe bu sorun değil. Hatta diğer anlatımda sürekli tak çıkar yapmamak için OTA üzeri kod güncellemeyi ele aldık ve oldukça zevkli bir deneyimdi. 
Ama ESP'nin bağlandığı WiFi'ye erişimimiz yoksa hatta ESP çok uzak bir yerde görev yapıyorsa ne yapmalıyız ? 
Bunun için ESP'nin internet üzerinden HTTP get komutu ile güncelleme yapmasını ele alacağız. 
Kullandığımız kod çok uzun gibi gözükse de güncellemeyi yapan aslında sadece bir satır. Diğer satırlar başka bir dosyada güncelleme var mı diye kontrol ediyor, güncelleme yapılırken hata oluşursa güncelleme iptal ediliyor ve ESP'nin donup kalmasına mani olunuyor. Fotoğrafta gördüğünüz #include <ESP8266httpUpdate.h> kütüphanesi ESP8266Wifi.h kütüphanesi ile birlikte kurulmuş oluyor. Eğer eksik ise bunu yüklemeniz gerekmektedir. 
İlk etapta kodu indirdikten sonra değiştirmemiz gereken versiyon numarası. Bu versiyon numarasını yüklemek istediğimiz update'ten önce +1 artırmamız gerekiyor. Çünkü kullandığımız kod update yapmadan önce internette firmware.version isimli dosyada saklı versiyon numarası ile karşılaştırılıyor. Eğer internetteki rakam kod içindeki rakamdan büyükse yeni versiyon hazır olduğu kabul ediliyor ve yeni firmware indiriliyor. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/11%20OTA%20HTTP%20get%20library.jpg)

İkinci olarak değiştirmemiz gereken konu, versiyon dosyasını sakladığımız adres ve firmware dosyasını sakladığımız adres. 
Bu adreslere password kullanmadan http ile erişim yapma imkanımız olmalı. Bunun için ücretli yada ücretsiz web hosting sağlayan bir servisten hizmet alıp ftp yada web upload ile dosya aktarabilme imkanımız olmalı. 
Ben güncelleme için zaten kullandığım internet sayfama [Hilmi-Soenmez.com](www.hilmi-soenmez.com) bir alt sayfa açıp ( /esp01 ) update dosyalarımı oraya yüklüyorum. Siz dosyaları dilediğiniz yere yükleyebilirsiniz. Yalnız örneğinde gözüktüğü gibi komple adresi ve dosya ismini internet tarayıcısına girip Enter'a bastığınızda sorunsuz erişebilmelisiniz. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/12%20OTA%20HTTP%20get%20update%20adress.jpg)

Nasıl oluşturulacağını birazdan ele alacağımız bu iki dosya internete yükledikten sonra bu şekilde kontrol edilmeyi ve indirilmeyi bekliyorlar. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/13%20OTA%20HTTP%20get%20update%20file%20upload.jpg)

Optomatik upload yapabilmek için bir kereliğine kodu usb port üzerinden yüklemeliyiz. 
Kodu yüklemeden önce versiyon numarasını kaçtan başlatacaksanız değiştirin, sonra her değişiklikte +1 artırmak üzere aynı rakamı bir editör içine yazıp kodunuzun yanına kayıt edin. Kayıt ederken hangi ismi ve uzantıyı veriyorsanız bunu kod içinde de aynı şekilde web adresinin peşine eklemelisiniz. 
Kullandığımız kod bu dosyayı açacak ve içindeki versiyon numarasına bakacak. Eğer bulduğu sayı kod içindeki aktüel sayıdan büyük ise update işlemini başlatacak. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/14%20OTA%20HTTP%20get%20version.jpg)

Kodumuzun aktüel halini PC'de bağlı iken yükle tuşuna basarak yüklüyorduk. Şimdi aktüel kodu *.bin uzantısı ile oluşturmak için Cntrl+ALT+S tuşlarına aynı anda basarak yada Menü çubuğundan Taslak/Derlenmiş binary'i çıkar seçenegi ile oluşturuyoruz. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/15%20OTA%20HTTP%20get%20firmware.jpg)

Bu işlemi yaptıktan sonra seçtiğimiz board ismi kodumuzun dosya ismi peşine eklenerek bir .bin dosyası oluşturularak .ino dosyası yanına kayıt edilecektir. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/16%20OTA%20HTTP%20get%20firmware%20ismi.jpg)

Oluşturduğumuz firmware dosyasını yine versiyon dosyasını yüklediğimiz gibi internete yükleyip adresini kodumuzda dosya ismi ile birlikte ekleyeceğiz. 


