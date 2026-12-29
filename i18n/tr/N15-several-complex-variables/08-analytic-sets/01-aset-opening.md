---
title: "Köşesi olan eğriler"
source: content/N15-several-complex-variables/08-analytic-sets/01-aset-opening.md
source_hash: "aa5d561f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A \subseteq \mathbb{C}^2$, $w^2 = z^3$ kümesi olsun. Bütün noktalarını biliyoruz.

$$ F : \mathbb{C} \to A , \qquad F(t) = (t^2, t^3) $$ {#eq:aset-cusp}

dönüşümü örtendir: $z \ne 0$ olan $(z, w) \in A$ için $t = w/z$ koyun. O zaman $t^2 = w^2/z^2 = z$ ve $t^3 = t \cdot t^2 = w$'dir. $z = 0$ olan tek nokta $F(0)$'dır. $t = w/z$ formülü $F$'nin birebir olduğunu da gösterir.

Ters dönüşüm süreklidir. $z \ne 0$ için $w/z$'dir ve $0$ yakınında $|t| = |z|^{1/2}$'dir. Demek ki topolojik uzay olarak $A$ düzlemdir.

Ters dönüşüm holomorf mudur? Bu, $0 \in \mathbb{C}^2$ yakınında, küçük $t$ için $g(t^2, t^3) = t$ olan holomorf bir $g$ fonksiyonu demek olurdu. $g = \sum g_{ij}z^iw^j$ yazarız. O zaman

$$ g(t^2, t^3) = g_{00} + g_{10}t^2 + g_{01}t^3 + g_{20}t^4 + g_{11}t^5 + \cdots . $$ {#eq:aset-cusp-pullback}

$t$'li terim yoktur. Demek ki böyle bir $g$ yoktur. $F$ dönüşümü holomorftur, birebir ve örtendir, tersi süreklidir ve yine de tersi, holomorf bir fonksiyonun kısıtlaması değildir.

Aynı hesap $A$'nın $0$'da bir köşesi olduğunu gösterir. $A$'nın $0$ yakınında 1 boyutlu bir karmaşık altmanifold olduğunu varsayalım (@def:hsev-submanifold). @prop:hsev-equations gereğince $0$ yakınında, $A$ üzerinde $g = 0$ ve $g'(0) \ne 0$ olan holomorf bir $g$ vardır. Ama o zaman @eq:aset-cusp-pullback serisi $0$'dır. $t^2$ ve $t^3$'ün katsayıları $g_{10}$ ve $g_{01}$'dir, dolayısıyla ikisi de $0$'dır ve $g'(0) = 0$'dır. Bu bir çelişkidir. $A$, öteki her noktada, $F$'nin $F'(t) \ne 0$ olan bir noktanın yakınındaki görüntüsüdür ve orada bir altmanifolddur.

Bu örnekten üç soru çıkar.

1. *Bu, aynı boyutlu açık kümeler arasındaki bir dönüşümün başına gelebilir mi?* $F'(0)$ türevi $0$'dır ve $F$ birebirdir. Tek değişkende birebir bir fonksiyonun türevinin sıfırı yoktur (@prop:argp-univalent-derivative). @sec:aset-hypersurface kısmında bunu, $\mathbb{C}^n$'nin açık bir kümesinden $\mathbb{C}^n$'ye giden dönüşümler için ispatlıyoruz.
2. *Genel bir sıfır kümesi kötü bir noktanın yakınında nasıl görünür?* $F$ dönüşümü $A$'nın iyi bir betimlemesidir. Üç ya da daha çok değişkenli fonksiyonların sıfırları için genel olarak böyle bir dönüşüm yoktur. @sec:aset-parametrization kısmında bir sıfır kümesini başka bir yolla betimliyoruz: bir $\mathbb{C}^d$'nin açık bir kümesi üzerinde sonlu sayıda yaprağı vardır.
3. *Kaç denkleme ihtiyacımız var?* Bir denklem $\mathbb{C}^2$'de bir eğri, iki denklem de sık sık $\mathbb{C}^3$'te bir eğri verir. $t \mapsto (t^3, t^4, t^5)$'in görüntüsü $\mathbb{C}^3$'te bir eğridir. Hiçbir iki fonksiyonun, bu eğri üzerinde sıfır olan bütün fonksiyonların idealini üretmediğini göreceğiz.

Resimler üzerine bir uyarı. Bir sıfır kümesinin yalnızca gerçek noktalarını çizebiliriz. @fig:aset-three sağda $x^2 = y^2z$ kümesini gösterir. $z < 0$ için resimde bir doğrudan başka bir şey yoktur. Karmaşık kümenin orada iki yaprağı vardır: $x = iy\sqrt{\lvert z \rvert}$ ve $x = -iy\sqrt{\lvert z \rvert}$; bunlar bu doğruda buluşur.

::: check chk:aset-opening
1. Hangi $t^m$ kuvvetleri, $0$ yakınında holomorf bir $g$ ile $g(t^2, t^3)$ biçimindedir? $t^7$ için bir $g$ verin.
2. $0 \in \mathbb{C}^2$ yakınında $g(t^2, t^3) = \sin t - t$ olan holomorf bir $g$ var mıdır?
:::
