---
title: "Akımlar"
source: content/N20-geometric-measure-theory/08-currents/index.md
source_hash: "d6a097d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yarıçapı $1/k$ olan $k$ çember alın ve bunları bir karenin üzerine yayın. Toplam uzunlukları her $k$ için $2\pi$'dir. Toplam uzunluk hiçbir zaman küçülmez ve çemberler karenin her noktasının yakınına gelir. Ama sabit tutulan pürüzsüz bir $1$-formun hepsi üzerindeki integrali $0$'a gider. @fig:curr-opening ilk aşamaları gösteriyor. Eğrilerin küme olarak limiti gereğinden fazlasını tutar, formlar üzerinde fonksiyonel olarak limiti ise bir sınırın gerek duyduğunu tutar.

::: figure fig:curr-opening {fig=n20-curr-opening width=0.95}
Kenarı $2$ olan bir karede yarıçapı $1/k$ olan $k$ çember, $k = 2, 4, 8$ için. Toplam uzunluk her karede $2\pi$'dir. $k$ diskin toplam alanı $\pi/k$'dir.
:::

Bu bölümde bir yüzey, formlara yaptığı şeydir. Böyle bir fonksiyonele *akım* denir. Akımın bir sınırı ve bir alanı vardır; böyle nesneleri toplayabilir, ileri itebilir, kesebilir ve karşılaştırabiliriz. Bölüm 9 en küçük alanlı yüzeyleri bulmak için akımları kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir formun kokütlesini ve bir akımın kütlesini hesaplamak;
- akımların sınırlarını ve görüntülerini hesaplamak ve homotopi formülünü kullanmak;
- en yüksek boyutlu bir normal akımın sınırlı değişimli bir fonksiyon olduğunu göstermek;
- hangi akımların doğrultulabilir ya da integral olduğunu söylemek ve bunları dilimlere ayırmak;
- bir düz normu iki yandan, bir dolguyla ve bir formla kestirmek.

## Ön koşullar

A2'den: dış kuvvetler ve iç çarpımları (@def:wedge-exterior-power, @prop:wedge-inner, @thm:wedge-gram-volume, @prop:wedge-induced). G4'ten: formlar, geri çekme ve $d$ (@def:dfm-k-form, @def:dfm-pullback, @thm:dfm-pullback-d, @thm:dfm-dd-zero), sınır yönlendirmesi (@def:stk-boundary-orientation), Stokes teoremi (@thm:stk-stokes) ve birimin ayrışımları (@thm:pou-partition-exists). N6'dan: Tonelli teoremi (@thm:fub-tonelli), baskın yakınsaklık (@thm:mct-dominated), monoton fonksiyonlar (@thm:ldiff-monotone) ve yumuşatıcılar (@prop:lsp-mollify). N7'den: dışbükey kümelerin ayrılması (@thm:hahn-separation-strict), fonksiyonellerin genişletilmesi (@thm:hahn-norming) ve dağılımlar (@def:lcvx-distribution).

Bölüm 1'den: vektör ölçüler (@prop:hcov-polar, @thm:hcov-vector-riesz). Bölüm 2'den: Lipschitz dönüşümlerinin genişletilmesi (@thm:lipf-kirszbraun) ve Rademacher teoremi (@thm:lipf-rademacher). Bölüm 4'ten: teğet düzlemler, parçalar ve doğrultulabilir kümeler üzerinde alan ve koalan formülleri (@cor:rcfb-locality, @lem:rcfb-pieces, @lem:rcfb-tangential, @thm:rcfb-area, @thm:rcfb-coarea). Bölüm 6'dan: sınırlı değişimli fonksiyonlar, bunların kompaktlığı ve koalan formülü (@def:fper-bv, @thm:fper-compactness, @thm:fper-coarea).

“Kısım 8.3” ve benzerleri bu bölüme gönderme yapar. $U$ her zaman $\mathbb{R}^n$'nin açık bir alt kümesidir ve $e_1, \dots, e_n$ standart tabandır. $\mathcal{H}^m$ ölçüsü Bölüm 1'deki sabiti taşır.
