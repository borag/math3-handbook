---
title: Verinin cevaplayabileceği bir soru sormak
source: content/S13-data-and-chance/01-asking-questions/index.md
source_hash: "3a4f96ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai okulu için yeni bir bisiklet parkı istiyor. Müdür ona şunu soruyor: “Kaç öğrenci okula bisikletle geliyor?” Mai bilmiyor. Sınıfındaki 30 öğrencinin her birine okula nasıl geldiğini soruyor ve cevapları @fig:ask-opening içinde bir sütun grafiği olarak çiziyor. Altı öğrenci bisikletle geliyor. Artık Mai'nin verisi var ve soruyu cevaplamaya başlayabilir.

::: figure fig:ask-opening {fig=s13-ask-opening width=0.55}
Mai'nin sınıfındaki 30 öğrencinin okula geliş biçimi: 12 yürüyor, 8 otobüse biniyor, 6 bisiklete biniyor ve 4 arabayla geliyor.
:::

Ama Mai'nin verisi tek bir sınıf hakkındaki bir soruyu cevaplıyor, müdür ise bütün okulu sordu. Mai'nin sorusu açık mıydı? Her öğrenci tek bir cevap verdi mi? Onun sınıfı diğer sınıflara benziyor mu? Bu bölümde verinin cevaplayabileceği bir soru sormayı, veriyi dikkatle toplamayı ve bir tabloda saymayı öğreneceksiniz.

::: note {for=teachers}
Bu bölüm her veri incelemesinin ilk adımını kurar: cevaplarında değişkenlik beklenen bir soru. İlk kısım istatistiksel soruyu tanımlar ve onu tek cevaplı bir sorudan ayırır. İkinci kısım veriyi kategorik ve nicel veri olarak sınıflandırır ve bir sayının bir kategoriyi adlandırabileceği konusunda uyarır. Üçüncü kısım veriyi çetele tablosu ve sıklık tablosuyla sayar, sıklıkların toplamının veri değerlerinin sayısına eşit olduğunu ispatlar ve sıklıkları kesirlere ve yüzdelere çevirir. Dördüncü kısım bir anketi dört adımda planlar ve birbiriyle çakışmayan, hiçbir şeyi dışarıda bırakmayan cevap seçenekleri yazar. Sık görülen hatalar tek cevaplı bir soru, kategorilerin aritmetik ortalaması, çakışan seçenekler ve farklı büyüklükteki grupların sayılarının karşılaştırılmasıdır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- istatistiksel bir soruyu tek cevaplı bir sorudan ayırmak;
- kategorik veriyi nicel veriden ayırmak;
- veriyi çetele tablosu ve sıklık tablosuyla saymak ve toplamı kontrol etmek;
- her sıklığı bütünün bir kesri ve yüzdesi olarak yazmak;
- açık cevap seçenekleriyle bir anket planlamak ve farklı büyüklükteki grupları yüzdelerle karşılaştırmak.

## Başlamadan önce

S2 ve S3'ten çetele tablolarını ve sütun grafiklerini, S8'den daire grafiklerini bilmeniz gerekir. S9'dan [[part-to-whole-ratio|parçanın bütüne oranı]] ve [[percent|yüzde]] kavramlarını bilmeniz gerekir. S5'ten bir kesri en sade biçimde yazmayı bilmeniz gerekir.
