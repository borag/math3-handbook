---
title: "Kompakt gruplar ve Peter-Weyl teoremi"
source: content/G12-lie-groups/07-peter-weyl-theorem/index.md
source_hash: "f0f4e76c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir topu, rastgele seçtiğiniz bir eksen çevresinde $90^\circ$ döndürün. Sonra yeni bir rastgele eksen çevresinde yeniden döndürün, sonra bir daha. Topun işaretli noktası kürenin üzerinde dolaşır ve birkaç dönmeden sonra ilk konumunun bütün izleri kaybolur (@fig:pewe-opening). Bunun için kaç dönme gerekir?

::: figure fig:pewe-opening {fig=g12-pewe-opening width=1.0}
Rastgele eksenler çevresinde $90^\circ$'lik 1, 2 ve 4 dönmeden sonra bir top. Noktalar, kuzey kutbunda bulunan noktanın 400 olası konumudur. Bir dönmeden sonra hepsi üst yarıdadır. Dört dönmeden sonra düzgün dağılmış görünürler.
:::

Çember üzerindeki bir yürüyüşü bir Fourier serisiyle incelemek kolaydır, çünkü $e^{imt}$ fonksiyonları hem homomorfizmadır hem de bir ortonormal taban oluşturur. Değişmeli olmayan bir grupta bu sayıların yerini matrisler alır. Bu bölüm, kompakt bir grubun üniter matris temsillerinin elemanlarının $L^2(G)$'deki her fonksiyonu kurmaya yettiğini ispatlar. İspat, temsilleri integral operatörlerinin özuzayları olarak bulur.

Kısım 7.2 elemanların ortogonal olduğunu ispatlar; Kısım 7.3 ve 7.4 operatörleri ve teoremi içerir. Kısım 7.5, her kompakt Lie grubunun bir matris grubu olduğu sonucunu çıkarır. Kısım 7.6'da Fourier serileri, Kısım 7.7'de bütün üniter temsiller, Kısım 7.8'de küreler ve projektif uzaylar üzerindeki fonksiyonlar vardır. Kısım 7.9 topla ilgili soruyu yanıtlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir temsili ayırmak için matris katsayılarının ve karakterlerin ortogonalliğini kullanmak;
- bir evrişim operatörünün neden kompakt olduğunu ve özuzaylarının Peter ile Weyl'in teoremini nasıl ispatladığını açıklamak;
- kompakt bir Lie grubunun üniter matrislerin kapalı bir grubuna izomorf olduğunu göstermek;
- kompakt bir grup üzerindeki bir fonksiyonu Fourier serisi olarak yazmak ve normunu katsayılardan hesaplamak;
- $L^2(G/H)$'nin indirgenemez parçalarını Frobenius karşılıklılığıyla bulmak;
- kompakt bir grup üzerindeki bir rastgele yürüyüşün Haar ölçüsüne uzaklığını sınırlamak.

## Ön koşullar

Bölüm 2 ve 3'ten: sürekli homomorfizmalar pürüzsüzdür ve kapalı alt gruplar Lie grubudur. Bölüm 5'ten: Haar ölçüsü ve değişmez iç çarpımlar. Bölüm 6'dan: $SU(2)$ ile $SO(3)$'ün indirgenemez temsilleri ve bunların karakterleri. N3'ten: Stone ile Weierstrass'ın teoremi. N6'dan: $L^p$ uzayları ve Fubini teoremi. N7'den: tam ortonormal sistemler ve kompakt öz-eşlenik operatörler için spektral teorem.
