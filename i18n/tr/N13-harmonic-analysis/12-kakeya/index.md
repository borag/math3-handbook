---
title: "Besicovitch kümeleri ve Kakeya problemi"
source: content/N13-harmonic-analysis/12-kakeya/index.md
source_hash: "259ae012"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluğu $1$ olan bir iğne düzlemde duruyor. İki ucu yer değiştirinceye dek hareket eder, dolayısıyla yol boyunca her yönü gösterir. Bunu yapabildiği bir bölgenin alanı ne kadar küçük olabilir?

@fig:hkk-opening üç bölge gösteriyor. En iyisi disk değildir, üçgen de değildir.

::: figure fig:hkk-opening {fig=n13-hkk-opening width=0.95}
Birim iğne, çapı $1$ olan bir diskte, yüksekliği $1$ olan bir eşkenar üçgende ve bir deltoitin içindeki bölgede. Alanlar $\frac\pi4 = 0.785$, $\frac{1}{\sqrt3} = 0.577$ ve $\frac\pi8 = 0.393$'tür.
:::

Cevap, alanın istediğimiz kadar küçük olabileceğidir. Hatta alanı $0$ olan ve her yönde bir birim doğru parçası içeren bir küme vardır. Böyle kümeler ilginç birer örnekten fazlasıdır. Frekansların bir diske keskin kesiminin, her $p \ne 2$ için $L^p$ üzerinde sınırsız bir operatör olduğunu gösterirler. Bu, Bölüm 6'nın bir diskin gösterge fonksiyonu üzerine sorusunu sonuca bağlar. Daha yüksek boyutlarda, böyle kümelerin ne kadar küçük olabileceği sorusu açık problemlere götürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ince üçgenleri, birleşimlerinin alanı küçük olacak biçimde üst üste kaydırmak;
- ölçüsü $0$ olan ve her yönde bir birim doğru parçası içeren bir küme kurmak ve bir iğneyi küçük bir alanda döndürmek;
- bütün yönlerdeki ince dikdörtgenler üzerindeki ortalamaların bir fonksiyonu denetlemediğini göstermek;
- düzlemde Kakeya maksimal fonksiyonunu sınırlamak ve düzlemdeki bir Besicovitch kümesinin boyutunun $2$ olduğu sonucunu çıkarmak;
- Fefferman'ın, yuvarın bir çarpan olmadığını söyleyen teoremini ispatlamak;
- $\mathbb{R}^n$'de boyut için alt sınırlar bulmak ve neyin bilindiğini, neyin açık olduğunu söylemek.

## Ön koşullar

N6'dan Hausdorff ölçüsü ve boyutu (@def:haus-dimension, @prop:haus-countable-stability) ve kutu sayma boyutu (@def:haus-box-dimension) gerekir. Bu kitaptan Bölüm 1'in maksimal fonksiyonları, çarpanlar (@def:hml-lp-multiplier, @prop:hml-rules), Hilbert dönüşümü (@ex:hht-half-line) ve fonksiyon listeleri (@thm:hlp-khinchin, @prop:hlp-marcinkiewicz-zygmund) gerekir. Kısım 12.8 ayrıca Bölüm 11'in genişletme operatörünü kullanır.

Bir $E \subseteq \mathbb{R}^n$ kümesinin ölçüsü $|E|$'dir ve $n = 2$ için buna alan deriz. $S^{n-1}$ birim küresinin yüzey ölçüsü $\sigma$'dır. Yön, bir $e \in S^{n-1}$ birim vektörüdür ve $e$ yönünde bir birim doğru parçası, bir $\{a + te : 0 \le t \le 1\}$ kümesidir. $E$'nin gösterge fonksiyonu $1_E$'dir. $c > 0$ ve $C$ sabitleri satırdan satıra değişebilir. Metin daha fazlasını söylemedikçe bunlar en çok $n$ ve $p$'ye bağlıdır.
