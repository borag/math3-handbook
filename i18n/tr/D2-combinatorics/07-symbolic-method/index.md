---
title: Etiketsiz yapılar için sembolik yöntem
source: content/D2-combinatorics/07-symbolic-method/index.md
source_hash: "8e4df97f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, bir ikili ağacı kökünden keserek Catalan sayılarının $C(x) = 1 + x C(x)^2$ denklemini buldu. Kesim, bir denklem olmadan önce bir resimdi: bir ikili ağaç ya boştur ya da bir kök ile bir çift ikili ağaçtan oluşur. Bu bölüm böyle resimleri bir yönteme çevirir. Nesneleri daha küçük nesnelerden kurmanın her yolu, örneğin bir seçim, bir çift, bir dizi ya da bir çoklu küme, üreteç fonksiyonlar üzerinde bir işleme dönüşür ve @fig:smb-opening içindeki resim bunları listeler.

::: figure fig:smb-opening {fig=d2-smb-opening width=1.0}
Sembolik yöntemin sözlüğü. Her satır bir yapıyı adlandırır, parçaları renkli kutularda olan küçük bir örnek çizer ve yapının dönüştüğü üreteç fonksiyon işlemini verir.
:::

Bu sözlükle, bir nesne sınıfının sözcüklerle verilen tanımı, hesap yapmadan üreteç fonksiyonu verir. Bir tam sayının bileşimleri, bölüntüler, kolyeler, Motzkin ve Schröder yolları ve her türlü ağaç, birkaç satırda ortaya çıkar. İkinci bir değişken, parça sayısı ya da yaprak sayısı gibi bir parametreyi kaydeder ve onun türevleri ortalamayı ve varyansı verir. Bölüm, Cayley'nin 1857'de saydığı köklü ağaçlarla biter. Orada bir köşenin çocuklarının sırası yoktur ve çoklu küme yapısı gerekir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir nesne sınıfını toplam, çarpım, dizi, çoklu küme, küme ve devir yapılarıyla tanımlamak ve üreteç fonksiyonunu yazmak;
- parçaları kısıtlanmış bileşimleri, kelimeleri ve bölüntüleri dizi ve çoklu küme yapılarıyla saymak;
- bir çoklu küme yapısının katsayılarını Pólya üstelini ve onun indirgeme bağıntısını kullanarak hesaplamak;
- Motzkin ve Schröder yolları ile düzlem ağaçları gibi özyinelemeli bir sınıfın denklemini yazmak ve ilk katsayılarını bulmak;
- bir parametreyi iki değişkenli bir üreteç fonksiyonda kaydetmek, ortalamasını ve varyansını bulmak;
- etiketsiz köklü ağaçları ve Otter formülüyle serbest ağaçları saymak.

## Ön koşullar

D1'den çarpımları, tersleri ve türevleriyle [[formal-power-series|formal kuvvet serileri]], [[ordinary-generating-function|üreteç fonksiyonlar]], [[catalan-number|Catalan sayıları]] ve [[integer-partition|tam sayı bölüntüleri]] (Bölüm 7) ile [[rooted-tree|köklü ağaçlar]] (Bölüm 11) gerekir. Bölüm 1'den [[plane-tree|düzlem ağaçları]], [[dyck-path|Dyck yolları]] ve devir lemması gerekir. F1'den [[euler-phi|Euler fonksiyonu]] gerekir.
