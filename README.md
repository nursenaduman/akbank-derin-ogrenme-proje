# MR Beyin Tümörü Tespiti

## Giriş

Bu projede, MR görüntülerinden beyin tümörlerini tespit etmek ve sınıflandırmak amaçlanmıştır. Kullanılan veri seti, dört farklı sınıftan (glioma, meningioma, pituitary ve sağlıklı) oluşmaktadır. Çalışmada temel olarak evrişimsel sinir ağı (CNN) tabanlı bir model kullanılmış, veri artırma teknikleri ile eğitim süreci desteklenmiş ve modelin doğruluk oranı değerlendirilmiştir. Teknik ayrıntılar ve kodlar notebook dosyasında markdown hücreleri ile açıklanmıştır.

## Metrikler

Model, doğrulama verisi üzerinde yaklaşık %92 doğruluk oranına ulaşmıştır. Özellikle sağlıklı ve pituitary sınıflarında yüksek başarı elde edilirken, glioma ve meningioma sınıflarında zaman zaman karışıklık gözlenmiştir. Genel olarak sonuçlar, CNN tabanlı yaklaşımın beyin tümörü sınıflandırmada etkili olduğunu göstermektedir.

## Ekler

Proje kapsamında temel eğitim ve değerlendirme adımlarının yanında, modelin karar verdiği bölgeleri incelemek için Grad-CAM yöntemi kullanılmıştır. Ayrıca eğitim sürecinde erken durdurma (EarlyStopping) ve öğrenme oranı azaltma (ReduceLROnPlateau) gibi yöntemlerle modelin genelleme kabiliyeti artırılmıştır. İlerleyen süreçte projeye arayüz eklenerek (örneğin Streamlit) kolay kullanım sağlanabilir.

## Sonuç ve Gelecek Çalışmalar

Bu çalışma, MR görüntülerinden beyin tümörlerinin sınıflandırılabileceğini göstermektedir. Gelecekte daha büyük ve çeşitli veri setleriyle çalışılarak modelin başarısı artırılabilir. Ayrıca transfer learning yöntemleri, farklı derin öğrenme mimarileri veya ensemble yaklaşımlar kullanılarak performans geliştirilebilir. Proje bir kullanıcı arayüzü ile desteklenerek daha geniş bir kullanım alanına taşınabilir.

## Linkler

https://www.kaggle.com/code/nursenadumann/akbank-brain-tumor-detection-project-cnn
