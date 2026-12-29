---
title: "Bağlantı: Atiyah ve Singer indeks teoremi"
source: content/N24-integral-equations/11-index-theorems/10-gkrn-link-n28.md
source_hash: "9b42c739"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bölümü, planlanan İndeks Teorisi cildine bağlar. Sonraki hiçbir şey ona dayanmaz. Manifoldlar üzerindeki operatörler hakkındaki ifadeler sözle ve ispatsız verilmiştir.

## İki tür sayı {#sec:gkrn-link-numbers}

$\operatorname{ind} T(a) = -\operatorname{wind} a$ teoreminin sol tarafında analizden gelen bir sayı vardır. Bir denklemin çözümlerini ve sağ taraf üzerindeki koşulları sayar. Sağ tarafında topolojiden gelen bir sayı vardır. Eğriyi büktüğümüzde değişmez ve onu bir kalemle bulabiliriz. Eşitliği iki yönde de kullanabiliriz. Eğriyi biliyorsak bir denklemin çözümleri olduğunu biliriz. Çözümleri biliyorsak bir eğri hakkında bir olgu biliriz.

İspat, böyle bir eşitliğin neden mümkün olduğunu gösterdi. Operatör biraz oynatılırsa ya da kompakt bir operatörle değiştirilirse sol taraf değişmez (@cor:gkrn-calkin). Demek ki yalnızca operatörün Calkin cebirinde sağ kalan kısmına ve yalnızca bu kısmın deformasyonlar altındaki sınıfına bağlı olabilir. Toeplitz operatörleri için bu kısım semboldür, yani çemberden $\mathbb{C} \setminus \{0\}$'a sürekli bir fonksiyondur. Bu fonksiyonların deformasyonlar altındaki sınıfları tam sayılardır.

## Eliptik operatörler {#sec:gkrn-link-elliptic}

Kapalı bir $M$ manifoldu, yani kompakt ve sınırı olmayan bir manifold üzerindeki diferansiyel operatörlerin yapısı aynıdır. Böyle bir $D$ operatörünün en yüksek mertebeden kısmı, ($M$'nin bir noktası, bu noktada bir $\xi \ne 0$ yönü) ikilileri üzerinde, değerleri matrisler olan bir fonksiyon verir. Buna *baş sembol* denir. Bu matrislerin hepsi tersinirse operatöre *eliptik* denir. Bu, $a$'nın sıfırı olmaması koşuludur.

Kapalı bir manifold üzerindeki eliptik bir operatör, uygun fonksiyon uzayları arasında bir Fredholm operatörüdür. Nedeni @sec:gkrn-gohberg-krein kısmındakidir. Sembolü ters olan bir operatör, kompakt operatörler farkıyla, $D$'nin bir tersidir. Demek ki $D$'nin bir indeksi vardır ve bu indeks yalnızca baş sembolün deformasyonlar altındaki sınıfına bağlıdır. Bu sayının ne olduğu sorusunu 1963'te Michael Atiyah ve Isadore Singer cevapladı [@atiyahsinger1963]. $D$'nin indeksi, topolojinin baş sembolden ve manifolddan hesapladığı bir sayıdır. Birçok durumda, $\frac{1}{2\pi i} \int \frac{a'}{a} \, dz$'nin çember üzerinde bir integral olması gibi, $M$ üzerinde bir integraldir.

| | bu bölüm | eliptik operatörler |
| --- | --- | --- |
| uzay | çember | kapalı bir $M$ manifoldu |
| operatör | $T(a)$ | bir $D$ diferansiyel operatörü |
| sembol | $a(z) \ne 0$ | $\xi \ne 0$ yönleri üzerinde tersinir matrisler |
| kompakt operatörler farkıyla ters | $T(1/a)$ | sembolü ters olan bir operatör |
| indeks | $-\operatorname{wind} a$ | sembolün topolojik bir sayısı |
| integral olarak | $-\frac{1}{2\pi i} \int \frac{a'}{a} \, dz$ | $M$ üzerinde bir integral |

## Sözle iki örnek {#sec:gkrn-link-examples}

*Çember.* Çember üzerindeki fonksiyonlara etki eden $\frac{d}{d\theta}$ operatörünün sıfır uzayı sabitlerdir ve $\frac{d}{d\theta} u = f$'nin ancak ve ancak $\int f \, d\theta = 0$ ise periyodik bir çözümü vardır. Demek ki indeksi $1 - 1 = 0$'dır. Gerçekten de boyutu tek sayı olan kapalı bir manifold üzerindeki her eliptik diferansiyel operatörün indeksi 0'dır. Çember üzerindeki Toeplitz operatörleri diferansiyel operatör değildir. $P$ izdüşümünü içerirler ve bu, başka indeksleri mümkün kılar.

*Yüzeyler.* $g$ delikli kapalı bir yüzey üzerinde, fonksiyonlardan ve 2. dereceden formlardan 1. dereceden formlara giden eliptik bir operatör vardır. $d$ türevinden ve onun eşleniğinden kurulur. İndeksi, $2 - 2g$ Euler karakteristiğidir. Bu durumda integral, eğriliğin integralinin $2\pi$'ye bölümüdür. Demek ki Gauss ve Bonnet teoremi bir indeks teoreminin özel durumudur.

Genel teoremin planlanan İndeks Teorisi cildindeki bir ispatı, @thm:gkrn-trace-formula yerine bir iz formülü kullanır. Orada kompakt hatalar manifold üzerindeki ısı denkleminden gelir. Fikir aynıdır: iki izin farkı, tersin seçimine bağlı değildir, dolayısıyla hesaplaması en kolay olan tersi seçebiliriz.
