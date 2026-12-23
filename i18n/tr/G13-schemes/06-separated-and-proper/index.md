---
title: "Ayrılmış ve has morfizmalar, değerleme ölçütleri"
source: content/G13-schemes/06-separated-and-proper/index.md
source_hash: "a59fddf6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir nokta bir doğru üzerinde hareket ediyor. Her $t \ne 0$ anında $t$ yerindedir. $t = 0$ anında nerededir? Afin doğru üzerinde orijindedir. Şimdi doğruda küçük değişiklikler yapın, hem de yalnızca noktanın vardığı yerde (@fig:vlc-opening). Doğrunun iki orijini varsa iki cevap vardır. Orijin çıkarılmışsa cevap yoktur. Projektif doğru üzerinde yalnız bir cevap vardır ve bu, hareket $1/t$ olup nokta sonsuza koştuğunda da değişmez.

::: figure fig:vlc-opening {fig=g13-vlc-opening width=0.95}
Üç şemada aynı hareketli nokta. Solda: iki orijinli doğru üzerinde iki limiti vardır. Ortada: orijini çıkarılmış doğru üzerinde limiti yoktur. Sağda: çember olarak çizilmiş projektif doğru üzerinde yalnız bir limiti vardır.
:::

Bunun arkasındaki iki özelliği topolojiden biliyorsunuz. Bir [[hausdorff-space|Hausdorff uzayında]] bir dizinin en çok bir limiti vardır, [[top-compact-space|kompakt]] bir metrik uzayda ise her dizinin, limiti olan bir alt dizisi vardır. Şemalar için bu sözcükler yardımcı olmaz. Bir doğrunun Zariski topolojisi Hausdorff değildir ve her afin şema kuazi kompakttır. Demek ki başka tanımlara ihtiyacımız var. Bir morfizma, belirli bir köşegen kapalı ise *ayrılmıştır*. Ayrılmış ve sonlu tipli ise ve tabanın her değiştirilmesinden sonra kapalı kümeleri kapalı kümelere gönderiyorsa *hastır*.

Bu tanımların ispatlarda kullanılması kolay, test edilmesi zordur. Bölümün ana sonuçları hareketli noktalarla bir test verir. Bir morfizma, her hareketli noktanın en çok bir limiti olduğunda ayrılmıştır, her birinin tam olarak bir limiti olduğunda hastır. $t$ zamanının rolünü A7'nin değerleme halkaları oynar. İki ölçütü de tam ispatlarıyla öğrenecek ve onları eğriler, projektif uzay ve koordinatları rasyonel olan noktalar için kullanacaksınız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir şemanın ayrılmış olup olmadığına afin parçalarından karar vermek;
- ayrılmışlığı, afin açık kümelerin kesişimleri, grafikler ve iki morfizmanın eşitliği için kullanmak;
- kuazi kompakt bir morfizmanın görüntüsünün kapalı olup olmadığını test etmek;
- noktaların verilen bir özelleşmesi için bir değerleme halkası bulmak;
- iki değerleme ölçütünü ifade edip ispatlamak ve her varsayımın nerede kullanıldığını söylemek;
- sonlu morfizmaların has olduğunu ve bir cisim üzerindeki has bir şemanın az sayıda regüler fonksiyonu olduğunu ispatlamak;
- normal bir eğriden has bir şemaya giden bir rasyonel dönüşümü genişletmek;
- $\mathbb{P}^n$'nin $k((t))$ üzerindeki bir noktasının limitini ve bir asal sayı modülünde indirgemesini hesaplamak.

## Ön koşullar

Bu kitabın Bölüm 3, 4 ve 5'i gerekir: projektif uzayın bir yerel halka üzerindeki noktaları (@thm:schm-local-points), lif çarpımları, taban değişimi ve kapalı alt şemalar. Bölüm 5 sonlu tipli morfizmaları ve sonlu morfizmaları verir. A7'den [[valuation-ring|değerleme halkaları]] ve ayrık değerleme halkaları (Bölüm 10), her şeyden önce de @thm:dede-existence gerekir. G7'nin varyeteleri (Bölüm 3 ve 12) klasik örnekleri verir.
