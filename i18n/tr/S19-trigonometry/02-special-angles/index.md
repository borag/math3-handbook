---
title: "Özel açılar ve tam değerler"
source: content/S19-trigonometry/02-special-angles/index.md
source_hash: "47ce6230"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her çizim takımında iki gönye vardır (@fig:spa-opening). Birinin açıları $45^\circ$, $45^\circ$ ve $90^\circ$'dir. Öbürünün açıları $30^\circ$, $60^\circ$ ve $90^\circ$'dir. Bu iki üçgenle en sık kullanılan açıları açıölçersiz çizebilirsiniz. Bu üçgenler aynı zamanda S16'nın iki özel üçgenidir ve kenarları tam olarak bellidir.

::: figure fig:spa-opening {fig=s19-spa-opening width=0.8}
Bir çizim takımındaki iki gönye. Biri bir karenin yarısıdır ve iki açısı $45^\circ$'dir. Öbürü bir eşkenar üçgenin yarısıdır ve açıları $30^\circ$ ve $60^\circ$'dir.
:::

Bir hesap makinesi $\sin 60^\circ \approx 0.8660$ verir. Bu, dört ondalık basamaklı bir gösterimdir ve sonraki basamaklar kaybolmuştur. Bu bölümde $\sin 60^\circ$'nin tam değerinin $\frac{\sqrt3}{2}$ olduğunu bulacağız. Tam değerlerle yuvarlama hatası olmadan hesap yapabilir, formülleri kontrol edebilir ve ondalık gösterimlerin gizlediği örüntüleri görebiliriz. Önce $30^\circ$, $45^\circ$ ve $60^\circ$ için, sonra $15^\circ$ ve $22.5^\circ$ için, en son da düzgün beşgenin yardımıyla $18^\circ$, $36^\circ$, $54^\circ$ ve $72^\circ$ için tam değerleri buluruz.

::: note {for=teachers}
Kısım 1, $30^\circ$, $45^\circ$ ve $60^\circ$ açılarının oranlarını S16'nın iki özel üçgeninden okur ve öğrencilerin ezberleyeceği tabloyu verir. Kısım 2 bu değerlerle hesap yapar: paydaları rasyonel yapar, üçgenleri tam değerlerle çözer ve oranının tam değerinden bir açıyı bulur. Kısım 3, $30^\circ$ ve $45^\circ$ açılarının yarısını bir ikizkenar üçgenle bulur ve $\tan 15^\circ = 2 - \sqrt3$ ile $\tan 22.5^\circ = \sqrt2 - 1$ değerlerini verir. Kısım 4, tepe açısı $36^\circ$ olan ikizkenar üçgeni ve kök formülünü kullanarak $\cos 36^\circ = \frac{1 + \sqrt5}{4}$ değerini bulur. Kısım 3 ve 4 yalnızca benzer üçgenleri ve Pisagor bağıntısını kullanır. Bölüm 10 aynı değerleri yarım açı formüllerinden yeniden elde eder. Zamanı az olan öğrenciler Kısım 1 ve 2'yi yapıp Bölüm 3'e geçebilir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $30^\circ$, $45^\circ$ ve $60^\circ$ açılarının sinüs, kosinüs ve tanjant değerlerini iki özel üçgenden bulmak ve bir örüntüden hatırlamak;
2. tam değerlerle hesap yapmak, paydayı rasyonel yapmak ve açıları özel olan bir dik üçgeni hesap makinesi olmadan çözmek;
3. bir dar açıyı, oranlarından birinin tam değerinden bulmak;
4. $15^\circ$, $75^\circ$ ve $22.5^\circ$ açılarının tam oranlarını bir ikizkenar üçgenle bulmak;
5. $18^\circ$, $36^\circ$, $54^\circ$ ve $72^\circ$ açılarının tam oranlarını altın üçgenle bulmak ve bunları düzgün beşgenle ilişkilendirmek.

## Başlamadan önce

Bölüm 1'den üç oranın tanımlarına (@def:rtt-trig), temel özelliklerine (@prop:rtt-basic), tümler açılar kuralına (@prop:rtt-complement) ve @cor:rtt-one-angle sonucuna ihtiyacınız var. S16'dan iki özel üçgene (@prop:pyt-special), ikizkenar üçgenin taban açılarına (@thm:cgr-base-angles ve @thm:iso-converse) ve AA benzerlik kuralına (@thm:smr-aa) ihtiyacınız var. S15'ten karekökleri, [[rationalize-denominator|paydayı rasyonel yapmayı]] (@def:surd-rationalize) ve kök formülünü (@thm:qf-formula) bilmeniz gerekir.
