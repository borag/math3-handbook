---
title: Aileler ve öğretmenler için bir not
source: content/S20-sequences-and-series/00-front/03-s20-for-teachers.md
source_hash: "d06bdb6b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap, 11 ve 12. sınıf öğrencileri içindir. Okulda diziler 12. sınıfta işlenir; bu kitap okul programından daha ileri gider. S18'den sonra gelir, bu yüzden öğrenciler üsleri, logaritmaları ve bileşik faizi bilir. S17'den fonksiyonları, S15'ten ikinci dereceden denklemlerin çözümünü bilirler.

## Kitap ne öğretiyor

Kitap bir diziyi, pozitif tam sayılar üzerinde tanımlı bir fonksiyon olarak ele alır. Bölüm 1'den 5'e kadar en basit iki tür incelenir: farkı sabit olan diziler ve oranı sabit olan diziler. Bu dizilerin toplamları için kapalı formüller bulunur. İspatlar klasik olanlardır: aritmetik seri için toplamın baştan sona ve sondan başa yazılması, geometrik seri için toplamın oranla çarpılıp çıkarılması. Bölüm 5 geometrik toplamı birikim planlarına ve kredilere uygular ve S18'deki bileşik faize dayanır.

Bölüm 6 ile 9 arası, ayrık matematik üzerine bir ilk dersin araçlarını verir: $\sum$ işareti, indirgeme bağıntısıyla tanımlanan diziler ve tümevarımla ispat. Bölüm 8 kitabın merkezidir. Önce bir tablodaki örüntünün ispat olmadığını, sonra tümevarımın böyle bir örüntüyü ispata dönüştürdüğünü gösterir. Bölüm 9, karelerin ve küplerin toplamları için tümevarımı ve bir teleskopik toplamı kullanır.

Bölüm 10 ve 11 sonsuzla tanıştırır. Bu bölümler sonsuz serinin toplamını kısmi toplamlarla tanımlar ve $|r| < 1$ için $\frac{a}{1 - r}$ formülünü kalan için açık bir sınırla ispatlar. Genel olarak limitler N1 Analiz kitabında ele alınır, bu yüzden bu kitap limiti tanımlamaz. Geometrik seriler ve onlarla karşılaştırılabilen birkaç seri için bir toplamın ne anlama geldiğini söyler.

## Dört sık güçlük

### Bir eksik, bir fazla

$a_5$'ten $a_{20}$'ye kadar kaç terim vardır? Birçok öğrenci 15 der. Cevap 16'dır, çünkü $a$'dan $b$'ye kadar doğal sayıların sayısı $b - a + 1$'dir. Bölüm 2, nedenini göstermek için çit direkleri çizer. Bölüm 6, bir toplamın indisi kaydırılırken buna geri döner.

### İspatlanması gerekeni varsayan bir tümevarım adımı

Öğrenciler tümevarım adımında çoğu zaman “formül her $n$ için doğru olsun” yazar, sonra onu $n + 1$ için kontrol eder. Bu, sonucu varsaymaktır. Adım, formülün bir $n$ için doğru olduğunu varsayar ve onu $n + 1$ için ispatlar. Bölüm 8, öğrencilerden başlamadan önce $n$ ve $n + 1$ için iki önermeyi yazmalarını ister.

### Unutulan başlangıç adımı

Bir tümevarım adımı yanlış bir önerme için de doğru olabilir. Örneğin $n = n + 1$ ise $n + 1 = n + 2$ olur. Başlangıç adımı olmadan hiçbir şey ispatlanmaz. Bölüm 8 bu örneği ve adımın bir $n$ değeri için bozulduğu, bütün atların aynı renkte olduğunu söyleyen ünlü “ispat”ı gösterir.

### Oranı 1 ya da daha büyük olan geometrik seri

Bir öğrenci $\frac{a}{1 - r}$ formülünü $r = 2$ için kullanırsa $1 + 2 + 4 + 8 + \dots = -1$ bulur. Bölüm 11, formülün neden $|r| < 1$ koşulunu istediğini gösterir: diğer oranlarda terimler küçülmez ve kısmi toplamlar bir değere yaklaşmaz. Öğrencilerden her seferinde önce oranın mutlak değerini kontrol etmelerini isteyin.

## Hesap makineleri ve veriler

Bölüm 4, 5 ve 11'de bilimsel bir hesap makinesi gerekir. Bölüm 5 ve 7'de bir elektronik tablo yardımcı olur: bir geri ödeme tablosu ya da Fibonacci sayıları, tek bir formülle bir sütunu doldurur. “Konuşalım” projeleri öğrencilerden, örneğin sıçrayan bir topun yükseklikleri gibi veriler toplamalarını ve bunları bir geometrik diziyle karşılaştırmalarını ister.
