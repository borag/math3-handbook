---
title: "Diferansiyeller ve pürüzsüz morfizmalar"
source: content/G13-schemes/10-smooth-morphisms/index.md
source_hash: "d3a1df4c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f = x^3 + 2x + 1$'in $\mathbb{F}_5$ üzerindeki grafiğinin beş noktası vardır (@fig:smo-opening). $(2, 3)$ noktasında bir teğet doğrusu var mıdır? Sonlu bir cisim üzerinde limit yoktur ve küçük sayılar da yoktur. Ama $y = 4x$ doğrusu $(2, 3)$'ten geçer ve $f - 4x = (x - 2)^2(x - 1)$'dir. Demek ki doğru grafikle $(2, 3)$'te iki kez, $(1, 4)$'te ise bir kez daha kesişir. $(2, 3)$'ten geçen başka hiçbir doğrunun orada çift katlı bir sıfırı yoktur.

::: figure fig:smo-opening {fig=g13-smo-opening width=0.7}
$x^3 + 2x + 1$'in $\mathbb{F}_5$ üzerindeki grafiği ve $(2, 3)$'teki $y = 4x$ teğet doğrusu. Program $4$ eğimini, karesi $0$ olan bir $\varepsilon$ sayısıyla bulur. Doğru grafikle $(1, 4)$'te yeniden kesişir.
:::

Bir polinomun türevi bir cebir kuralıdır. Bu bölüm bu kurala bir yuva verir: halkaların her $A \to B$ homomorfizması için bir $\Omega_{B/A}$ modülü ve şemaların her morfizması için bir $\Omega_{X/S}$ kuazi koherent demeti. Liflerinin rankı, bir morfizmanın nerede bir çarpımın izdüşümü gibi davrandığını söyler. Böyle bir morfizma *pürüzsüzdür*.

Tam sayı katsayılı bir eğri, her $p$ asalı için $\mathbb{F}_p$ üzerinde bir eğri verir. $\mathbb{F}_p$ üzerindeki eğrinin hangi $p$'ler için tekil bir noktası vardır? Bölümün sonunda bunu tek bir eğri için yanıtlayabilirsiniz, bir program ise birçok eğri için yanıtlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir cebirin diferansiyeller modülünü denklemlerinden hesaplamak;
- diferansiyellerin iki tam dizisini kullanmak ve solda nerede tam olmadıklarını bulmak;
- bir morfizmanın pürüzsüz, étale ya da dallanmamış olup olmadığına karar vermek ve göreli boyutunu bulmak;
- bir cisim üzerindeki pürüzsüz şemaları düzenli şemalarla, mükemmel olmayan bir cisim üzerinde de, karşılaştırmak;
- pürüzsüz bir şemanın noktalarını adım adım kaldırmak ve bundan Hensel lemmasını elde etmek;
- projektif uzayın ve pürüzsüz bir hiperyüzeyin kanonik demetini hesaplamak;
- $\mathbb{Z}$ üzerindeki bir düzlem eğrisinin tekil olduğu asalları bulmak.

## Ön koşullar

Bu kitabın Bölüm 1-5'i ile Bölüm 8'i ve Bölüm 6'dan köşegen gerekir. En sık dual sayılar (@def:aff-thickening), yerel olarak sonlu sunumlu morfizmalar (@def:mph-finite-type) ve bir kuazi koherent demetin lifleri (@prop:qcoh-nakayama) geçer. A7'den metin düzenli yerel halkaları (Bölüm 11) ve tam yerel halkaları (Bölüm 8) kullanır. A6'dan parçalanan tam dizileri (Bölüm 3) ve dış kuvvetleri (Bölüm 8) kullanır. A5'ten ayrılabilir genişlemeleri (Bölüm 4) kullanır. G7'den ayıran aşkınlık tabanlarını (Bölüm 4) kullanır ve yeni kavramları pürüzsüz noktalarla (Bölüm 5) ve kanonik bölenlerle (Bölüm 8) karşılaştırır. Yalnızca Kısım 10.10, iki gösterimi birbirine bağlamak için Bölüm 9'un bölenlerinden söz eder.
