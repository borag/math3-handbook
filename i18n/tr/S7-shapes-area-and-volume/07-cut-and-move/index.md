---
title: "Kesip taşımak: paralelkenarlar, üçgenler ve yamuklar"
source: content/S7-shapes-area-and-volume/07-cut-and-move/index.md
source_hash: "8e6754f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulun üç tarhlı yeni bir bahçesi var. Canan, Eren ve Kim bu tarhlar için kompost almalı. Bir torba kompost bir metrekarelik yeri kaplar, bu yüzden her tarhın alanını bilmeleri gerekir. Kareli kâğıda bir plan çizerler ve her metrekare için bir kare ayırırlar. @fig:cutm-opening içindeki resme bakın.

::: figure fig:cutm-opening {fig=s7-cutm-opening width=0.95}
Üç tarhın planı. Her kare 1 m'ye 1 m'dir. A tarhı bir paralelkenar, B tarhı bir üçgen, C tarhı bir yamuktur.
:::

Eren, “Kareleri sayalım,” diyor. Ama eğik kenarlar birçok kareyi parçalara bölüyor. Parçalar yarım kareler, üçte birler ve tuhaf şekiller. Bunları toplamak zor. Kim'in başka bir fikri var. A tarhını kâğıt plandan kesiyor. Sonra sol ucundaki küçük üçgeni kesip sağ ucuna koyuyor. İki kenar birbirine oturuyor ve şekil artık 4 m'ye 3 m'lik bir dikdörtgen. Kim, “Bunda $4 \times 3 = 12$ kare var,” diyor, “yani A tarhı için 12 torba gerekir.”

Kesmek alanı değiştirmez, taşımak da değiştirmez. Böylece Kim, eğik bir şeklin alanını Bölüm 6'daki dikdörtgen kuralıyla buldu. Bu bölümde bu fikri tekrar tekrar kullanacaksınız. Bir şekli keseceksiniz, parçaları taşıyacaksınız ve alanını bildiğiniz bir şekil elde edeceksiniz. Sonra kısa bir kural yazacaksınız. Böylece bir dahaki sefere alanı makas kullanmadan bulabileceksiniz.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir şeklin bir tabanını seçmek ve bu tabana ait yüksekliği, şeklin içinde ya da dışında bulmak;
- paralelkenarın alanını taban çarpı yükseklik olarak bulmak;
- üçgenin alanını taban çarpı yüksekliğin 2'ye bölümü olarak bulmak, yükseklik üçgenin dışına düştüğünde de;
- yamuğun alanını, paralel kenarların toplamı çarpı yüksekliğin 2'ye bölümü olarak bulmak;
- alandan eksik bir tabanı ya da yüksekliği bulmak;
- kareli kâğıt üzerindeki bir şeklin ya da üçgenlerden, dikdörtgenlerden ve yamuklardan oluşan bir şeklin alanını bulmak.

## Başlamadan önce

Bir dikdörtgenin alanının uzunluk çarpı genişlik olduğunu biliyorsunuz (Bölüm 6). [[perpendicular|Dik]] ve [[parallel|paralel]] doğruları ve gönyeyle nasıl [[right-angle|dik açı]] çizileceğini biliyorsunuz (Bölüm 1). Bölüm 3'ten [[parallelogram|paralelkenarı]], [[trapezoid|yamuğu]] ve [[obtuse-triangle|geniş açılı üçgeni]] biliyorsunuz. Ayrıca bir [[composite-shape|bileşik şeklin]] daha basit şekillerden oluştuğunu da biliyorsunuz (Bölüm 6). Yanınızda kareli kâğıt, cetvel, gönye, makas ve yapıştırıcı bulundurun. Bu bölümde kâğıttan birçok şekil keseceksiniz.

::: note {for=parents}
Bu bölüm paralelkenar, üçgen ve yamuk için alan kurallarını verir. Her kural, şekli bir dikdörtgene ya da bir paralelkenara dönüştüren bir kesme ve taşıma işleminden çıkar. Lütfen çocuğun gerçekten kâğıt kesmesine izin verin. Bir paralelkenarı kesip ondan bir dikdörtgen yapan çocuk kuralı yıllarca hatırlar. En sık yapılan hata, yükseklik yerine eğik kenarı çarpmaktır. Bir başka hata, üçgen için 2'ye bölmeyi unutmaktır. Çocuktan, herhangi bir hesaptan önce her resimde yüksekliği bir parmakla ya da gönyeyle göstermesini isteyin.
:::
