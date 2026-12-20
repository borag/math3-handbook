---
title: Özdeğerleri çok uzağa kayan bir matris
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/01-ept-opening.md
source_hash: "18a21d83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$J$, özdeğeri 0 olan 16 mertebeli Jordan bloğu olsun. $E$ ise $(16, 1)$ köşesinde tek bir $10^{-16}$ elemanı olan matris olsun. Bu, yaklaşık bir birim yuvarlamadır ($u = 2^{-53} \approx 1.1 \cdot 10^{-16}$). İlk sütuna göre açılım şunu verir:
$$ \det(z I - J - E) = z^{16} - 10^{-16} . $$ {#eq:ept-corner}
Kökleri @fig:ept-opening içindeki $0.1 \, e^{2 \pi i k / 16}$ biçimindeki 16 noktadır. $10^{-16}$ kadar bir değişiklik özdeğeri $0.1$ kadar kaydırmıştır.

C1'de, $\lVert E \rVert_2 \le 1/n$ olduğunda $J_n(\lambda) + E$ matrisinin her $\mu$ özdeğerinin $\lvert \mu - \lambda \rvert \le (n \lVert E \rVert_2)^{1/n}$ eşitsizliğini sağladığını ispatlamıştık (@prop:evc-jordan-perturbation). Burada sınır $(1.6 \cdot 10^{-15})^{1/16} = 0.119$ olur. $n$ büyüklüğünde tek bir Jordan bloğu olan bir özdeğer, pertürbasyonun $n$-inci kökü gibi kayar. Bu yüzden koşul sayısı sonsuzdur.

## Simetrik bir matriste aynı değişiklik

$T$, köşegeninde 2, köşegenin yanında $-1$ bulunan 16 mertebeli simetrik üç köşegenli matris olsun. Aynı köşe elemanını ekleyin. Bauer-Fike teoremi (@prop:man-bauer-fike) gereğince özdeğerler en çok $10^{-16}$ kadar kayar. $T + E$ ve $T$ için hesaplanan özdeğerler $10^{-14}$ içinde, yani yuvarlama düzeyinde uyuşur.

Fark özvektörlerdedir: $T$'nin özvektörlerinden oluşan bir ortonormal taban vardır. $J$'nin ise ölçekleme farkıyla yalnızca bir özvektörü vardır.

## Hesaplanan bir özdeğer ne demektir

C1'deki QR algoritması, $\lVert E \rVert_2$ değeri $u \lVert A \rVert_2$'nin ılımlı bir katı olan bir $A + E$ matrisinin kesin özdeğerlerini hesaplar. Bu yüzden soru şudur: hangi $z$ için, $z$ sayısı $A + E$ matrisinin bir özdeğeri olacak biçimde bu büyüklükte bir $E$ vardır?

Jordan bloğu için cevap, yarıçapı yaklaşık 0.1 olan dairedir. $z = 0.1$ noktasında $z I - J$ matrisinin en küçük tekil değeri $0.99 \cdot 10^{-16}$'dır. Dairenin her noktası, 0 kadar iyi bir cevaptır, çünkü veriler özdeğeri daha yakından belirlemez.

@sec:ept-left-right ve @sec:ept-normality kısımları özdeğerlerin duyarlılığını ölçer. @sec:ept-hermitian ve @sec:ept-subspaces kısımları Hermitsel matrisleri ele alır. @sec:ept-pseudospectra kısmı buna benzer daireler çizer. @sec:ept-field kısmı ise $\lVert A^k \rVert$ ve $\lVert e^{tA} \rVert$ büyüklüklerine geçer.

::: check chk:ept-opening
1. $n = 8$ ve $\varepsilon = 10^{-16}$ için $J_n + \varepsilon e_n e_1^{\mathsf T}$ matrisinin özdeğerlerini bulun. Modülleri nedir?
2. Bauer-Fike teoremi $T$ matrisi için neden $\lVert E \rVert_2$ sınırını verir?
3. Bir program, $J_{16}$'ya $10^{-16}$ içinde yakın bir matris için $0.05$ özdeğerini döndürüyor. Programın yanlış olduğunu söyleyebilir misiniz?
:::
