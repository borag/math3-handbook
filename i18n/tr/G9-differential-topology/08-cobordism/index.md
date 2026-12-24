---
title: Kobordizm
source: content/G9-differential-topology/08-cobordism/index.md
source_hash: "6acdf36d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir pantolon alın ve yalnızca kenar kıvrımlarına bakın. Üstte bir çember, altta iki çember vardır. Aralarındaki kumaş kompakt bir yüzeydir ve üç çember onun sınırıdır. @fig:cobd-opening bunu bir film gibi gösterir: yatay dilimler bir çemberle başlar, çemberin beli incelir, çember bir an için kendini keser ve sonra iki çember olur.

::: figure fig:cobd-opening {fig=g9-cobd-opening width=1.0}
(a) Bir pantolon yüzeyi $W$; sınırı $M$ çemberinden ve $M'$'nin iki çemberinden oluşan bir yüzey. (b) $W$'nin yukarıdan aşağıya beş dilimi. Üçüncüsü yüksekliğin eyer noktasından geçer.
:::

Bu bölüm iki kapalı manifoldu, birlikte kompakt bir manifoldun sınırı iseler aynı sınıfa koyar. O zaman bir simit ile bir küre aynıdır, bir projektif düzlem ile bir küre ise aynı değildir. Bu bağıntı çok şeyi unutur, bu yüzden az sayıda sınıf vardır ve bu sınıflar toplanabilir ve çarpılabilir. Aynı fikir çatılarla birlikte, bir küreden daha küçük boyutlu bir küreye giden dönüşümleri sayar: çatısıyla birlikte çizilmiş bir çember, bir $S^3 \to S^2$ dönüşümünün yerine geçer. Kaç dönüşüm vardır ve hangi sayılar bir manifoldun sınır olmadığını gösterir?

Kendi başınıza okuyorsanız önce Kısım 8.1, 8.2, 8.3 ve 8.6'yı okuyun. Bölüm 9 kobordizmler ve onların kulpları üzerine kuruludur, Bölüm 10 ise imzaya ve @eq:cobd-l-genus eşitliğine ihtiyaç duyar. Kısım 8.4, 8.5 ve 8.7 ikinci bir okumayı bekleyebilir. Bu cildin sonraki hiçbir bölümü onlara ihtiyaç duymaz ve Kısım 8.6'nın Kısım 8.5'ten aktardıklarını ispatsız kabul edebilirsiniz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- boyutu en çok $2$ olan kapalı bir manifoldun sınır olup olmadığına karar vermek ve $\mathfrak{N}_n$ ile $\Omega_n$ içindeki sınıflarla hesap yapmak;
- bir kobordizmi bir cerrahiler zincirine dönüştürmek ve boyutu en az $4$ olan bir manifoldu cerrahilerle basit bağlantılı yapmak;
- bir $M \to S^k$ dönüşümünden çatılı bir altmanifolda gitmek ve geri dönmek;
- bir $S^3 \to S^2$ dönüşümünün sınıfını bir kenetlenme sayısından, bir $S^{n+1} \to S^n$ dönüşümünün sınıfını ise bir çatının dönüşlerinden bulmak;
- bir Thom uzayına giden bir dönüşümün kapalı bir manifoldu kobordizm farkıyla nasıl betimlediğini açıklamak;
- bir manifoldun ve bir tam sayı katsayılı formun imzasını hesaplamak ve bunu bir manifoldun sınır olmadığını göstermek için kullanmak;
- $\mathfrak{N}_n$'nin boyutunu ve $\Omega_n$'nin rankını üreteç fonksiyonlardan bulmak.

## Ön koşullar

Bölüm 2'den transversallik teoremlerine (@thm:trnv-extension, @thm:trnv-parametric), sınırı olan ters görüntülere (@thm:trnv-preimage-boundary) ve gömülü disklere (@prop:trnv-discs) ihtiyacınız var. Bölüm 4'ten dereceye, Poincaré-Hopf teoremine (@thm:oint-poincare-hopf) ve kenetlenme sayısına (@def:oint-linking-number) ihtiyacınız var. Bölüm 5'ten tüplere (@thm:tubn-tubular) ve yapıştırmaya (@prop:tubn-gluing) ihtiyacınız var. Bölüm 7'den cerrahiye ve cerrahinin izine (@def:hndl-surgery, @prop:hndl-trace) ve sınırı olan bir manifold için dualiteye (@thm:hndl-duality) ihtiyacınız var.

G4'ten Stokes teoremine (@thm:stk-stokes) ve [[boundary-orientation|sınır yönlendirmesi]] kavramına ihtiyacınız var. G5'ten van Kampen teoremiyle (@thm:svk-van-kampen) birlikte [[fundamental-group|temel grup]] kavramına, [[cup-product|kup çarpımı]] ile [[fundamental-class|temel sınıf]] kavramlarına ve Hopf değişmezine (@def:cup-hopf-invariant) ihtiyacınız var. Doğrusal cebirden simetrik bir formun imzasına (@def:form-signature) ihtiyacınız var.
