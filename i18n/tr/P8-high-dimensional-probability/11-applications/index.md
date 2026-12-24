---
title: "Uygulamalar: kovaryans kestirimi ve seyrek geri kazanım"
source: content/P8-high-dimensional-probability/11-applications/index.md
source_hash: "57841deb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içindeki $N$ noktalık bir örneklem, bir dağılımın şeklini ancak kısmen gösterir. @fig:aps-opening düzlemdeki bir Gauss vektörünün üç örneklemini içerir. $n$ büyükse ve şeklin her yönde doğru olması gerekiyorsa, $N$ ne kadar büyük olmalıdır?

::: figure fig:aps-opening {fig=p8-aps-opening width=0.9 panels=3}
Düzlemdeki bir Gauss vektörünün $\langle x, \Sigma^{-1} x \rangle = 4$ elipsi, kesikli çizgiyle, ve bir örneklemin $\Sigma_N$ matrisi için aynı elips, düz çizgiyle. Noktalar örneklemdir. (a) $N = 5$. (b) $N = 20$. (c) $N = 200$. Çerçevenin dışındaki noktalar gösterilmemiştir.
:::

Bölümün ikinci sorusunda veri sayısı bilinmeyen sayısından azdır. $\mathbb{R}^n$ içindeki bir vektörün $m$ doğrusal ölçümünü biliyoruz ve $m$, $n$'den çok daha küçüktür. Vektörün sıfırdan farklı koordinatları az sayıdaysa, dışbükey bir program onu ölçümlerden bulur.

Her iki cevap da satırları bağımsız ve rastgele olan, bir kümenin vektörlerinin uzunluklarını neredeyse koruyan bir matris kullanır. Birinci soruda küme bütün küredir. İkincisinde kürenin küçük bir parçasıdır ve Gordon teoremi bu parçanın genişliğini yeterli olan ölçüm sayısına çevirir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- alt Gauss vektörler ve sınırlı vektörler için, bir kovaryans matrisini bulmaya kaç örneğin yettiğini söylemek;
- birinci temel bileşenin hatasını özdeğerler arasındaki aralıkla sınırlamak;
- bir vektörün tam geri kazanımını bir dışbükey koni ve bir matrisin çekirdeği ile betimlemek;
- seyrek vektörler ve düşük ranklı matrisler için yeterli olan Gauss ölçümlerini saymak;
- rastgele bir matrisin kısıtlı izometrisini ispatlamak ve bunu bütün seyrek vektörler için aynı anda kullanmak;
- sınırlı bir kümenin rastgele bir kesitinin büyüklüğünü ve gürültülü bir geri kazanımın hatasını sınırlamak;
- en küçük $\ell^1$ normlu çözümü hesaplamak.

## Ön koşullar

Bölüm 1: @prop:sgv-norm, @sec:sgv-psi1, @lem:sgv-product, @eq:sgv-bernstein-weights. Bölüm 2: @sec:rvd-isotropic, @def:rvd-sub-gaussian, @prop:rvd-product, @ex:rvd-basis. Bölüm 5: @thm:lsi-herbst, @thm:lsi-poincare. Bölüm 6: @prop:rmn-volume, @eq:rmn-net-symmetric, @ex:rmn-coupon, @cor:rmn-isometry, @thm:rmn-davis-kahan. Bölüm 7: @cor:mci-expectation, @eq:mci-effective-rank. Bölüm 8: @thm:gcp-sudakov-fernique, @thm:gcp-gaussian-matrix, @prop:gcp-width, @prop:gcp-width-table, @thm:gcp-escape, @exr:gcp-sparse. A1: @thm:spectral-real, @thm:norm-sigma. A2: @cor:man-weyl. P1: @thm:union-bound.

Vektörler sütundur, $\lvert x \rvert$ Öklid uzunluğudur ve $\lVert x \rVert_1 = \sum_i \lvert x_i \rvert$ olur. Bir matrisin normu en büyük tekil değeridir. $x$'in desteği $\{ i : x_i \ne 0 \}$ kümesidir ve destek en çok $s$ elemanlıysa $x$ vektörü $s$-seyrektir. Bölüm 8'deki gibi $a_k$, $\mathbb{R}^k$ içindeki bir standart Gauss vektörünün ortalama uzunluğudur, dolayısıyla $\sqrt{k - 1} \le a_k \le \sqrt k$ olur. Programlar `examples/P8/recovery/` klasöründedir.
