---
title: "Dönen bir iğne"
source: content/N13-harmonic-analysis/12-kakeya/01-hkk-opening.md
source_hash: "4bf6b352"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kakeya'nın problemi

İlk sayfanın sorusu **Kakeya iğne problemi**dir (Kakeya needle problem). Kakeya bunu 1917'de sordu. Kesin olarak söylersek, bir $K \subseteq \mathbb{R}^2$ kümesi ve bir birim doğru parçasının $K$ içinde sürekli bir hareketini arıyoruz. Sonunda doğru parçası başlangıçta olduğu yerdedir, ama uçları yer değiştirmiştir.

Çapı $1$ olan bir diskte iğne merkezinin çevresinde döner. Yüksekliği $1$ olan bir eşkenar üçgende köşelerin çevresinde sırayla döner (@exr:hkk-triangle). Pál, alanı daha küçük olan hiçbir konveks kümenin yetmediğini ispatladı [@pal1921]. Kümenin konveks olması gerekmiyorsa daha küçük olabilir.

::: example ex:hkk-deltoid (Deltoit)
Yarıçapı $\frac14$ olan bir çember, yarıçapı $\frac34$ olan bir çemberin içinde yuvarlansın. Küçük çemberin bir noktası
$$ z(\theta) = \tfrac12 e^{i\theta} + \tfrac14 e^{-2i\theta} \qquad (0 \le \theta \le 2\pi) , $$
eğrisini, yani *deltoit*i çizer. $z(-\frac\theta2)$ ve $z(-\frac\theta2 + \pi)$ noktaları $\frac14 e^{i\theta} \pm \frac12 e^{-i\theta/2}$'dir. Demek ki aralarındaki doğru parçasının uzunluğu $1$, yönü $e^{-i\theta/2}$'dir. Bu parça, eğrinin $z(\theta)$'daki teğetinin üzerindedir. $\theta$, $0$'dan $2\pi$'ye giderken doğru parçası deltoitin içinde $\pi$ açısıyla döner. Alan $\frac\pi8$'dir (@exr:hkk-deltoid).
:::

Birkaç yıl boyunca en iyi bölge deltoit gibi göründü. Ama iğne probleminde en küçük alan yoktur.

## İki küme

Asıl güçlük hareket değildir. Konunun merkezindeki nesne, bütün yönlerde doğru parçaları olan küçük bir kümedir.

::: definition def:hkk-besicovitch-set (Besicovitch kümesi) {lean="none: Mathlib has no Besicovitch sets"}
$\mathbb{R}^n$'de, ölçüsü $0$ olan ve her $e \in S^{n-1}$ yönünde bir birim doğru parçası içeren bir kümeye **Besicovitch kümesi** (Besicovitch set) denir.
:::

Besicovitch, düzlemde böyle bir kümeyi Kakeya'nın sorusunu öğrenmeden önce kurmuştu. Sonra 1928'de iğne problemini aynı fikirle çözdü [@besicovitch1928]. Her yönde bir birim doğru parçası içeren, ölçüsü ne olursa olsun bir kümeye çoğu zaman *Kakeya kümesi* denir. $n = 1$ için bu küme, uzunluğu $1$ olan bir aralık içerir, dolayısıyla doğru üzerinde Besicovitch kümesi yoktur. $n \ge 2$ için bu kümelerin varlığı şaşırtıcıdır, çünkü düzlem, doğru parçalarının iki boyutunu gerektirir: biri yön için, biri uzunluk için.

Kümeyi iki adımda kurarız. Kısım 12.2 bir üçgeni ince üçgenlere keser ve bunları birbirinin üzerine kaydırır. Bu, bütün yönleri korur ve alanı küçültür. Kısım 12.3 bunu gittikçe küçülen ölçeklerde yineler ve kompaktlık, alanı $0$ olan bir küme verir.

Bundan sonra kuruluşu analizde kullanırız. $L^p$ üzerinde bir operatörün sınırı için çoğu zaman geometrik bir test vardır: operatörü ince tüplerin bir birleşiminin gösterge fonksiyonuna uygularız. O zaman tüplerin örtüşmesi, üçgenlerin örtüşmesidir.

::: check chk:hkk-opening
1. İğne üçgenin her köşesinde hangi açıyla döner?
2. Çapı $1$ olan disk neden her yönde bir birim doğru parçası içerir, ama çapı daha küçük olan hiçbir disk içermez?
3. $K$, yatay eksenle açısı $[0, \frac\pi2]$'de olan her yönde bir birim doğru parçası içersin. Alanı en çok $2|K|$ olan ve her yönde bir birim doğru parçası içeren bir küme kurun.
:::
