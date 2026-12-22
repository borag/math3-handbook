---
title: "Koordinat inişi"
source: content/C5-data-analysis/04-ridge-lasso/04-rgl-coordinate.md
source_hash: "86027d1b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

C4 lassoyu proksimal gradyan yöntemiyle çözdü (@alg:prox-ista) ve kuadratik fonksiyonları her seferinde bir koordinat boyunca minimize etti (@alg:gdes-coordinate). Lasso için bir koordinat boyunca minimumun kapalı bir biçimi vardır: yumuşak eşikleme. Koordinatları sırayla dolaşmak, lassoyu uydurmanın standart yoludur [@friedman2010].

## Bir koordinat

::: proposition prop:rgl-coordinate-update (Koordinat güncellemesi)
$b_j$ dışındaki bütün katsayıları sabitleyin ve $r_j = y - \sum_{k \ne j} x_k b_k$, $b_j$'nin terimi olmadan hesaplanan artık olsun. @eq:rgl-lasso amaç fonksiyonunun, $b_j$'nin fonksiyonu olarak, tek minimum noktası şudur:
$$ b_j = \frac{S_\lambda\big( x_j^{\mathsf T} r_j / n \big)}{\lVert x_j \rVert^2 / n} . $$ {#eq:rgl-cd-update}
Standartlaştırılmış sütunlar için payda 1'dir.
:::

::: proof
$a = \lVert x_j \rVert^2 / n > 0$ ve $c = x_j^{\mathsf T} r_j / n$ olsun. $y - Xb = r_j - x_j b_j$ olduğundan amaç fonksiyonu, $s = b_j$'nin fonksiyonu olarak şudur:
$$ \frac{1}{2n} \lVert r_j - x_j s \rVert^2 + \lambda \lvert s \rvert + C = a \Big( \frac12 \big( s - \tfrac{c}{a} \big)^2 + \frac{\lambda}{a} \lvert s \rvert \Big) + C' , $$
burada $C$ ve $C'$, $s$'ye bağlı değildir. @prop:prox-soft-thresholding gereğince parantezin tek minimum noktası $S_{\lambda/a}(c/a)$'dır. @eq:prox-soft eşitliğinden, $a > 0$ için $S_{\lambda/a}(c/a) = S_\lambda(c)/a$ olur.
:::

::: lean prop:rgl-coordinate-update
:::

Güncelleme $x_j^{\mathsf T} r_j$ değerini gerektirir. $r = y - Xb$ tam artığını güncel tutun. O zaman $x_j^{\mathsf T} r_j = x_j^{\mathsf T} r + \lVert x_j \rVert^2 b_j$ olur ve $b_j$'nin $\delta$ kadar değişmesi $r$'yi $-\delta x_j$ kadar değiştirir. Her güncelleme $O(n)$ işleme, bütün koordinatlar üzerinde bir tarama da bir gradyan adımı gibi $O(np)$ işleme mal olur.

::: algorithm alg:rgl-lasso-cd (Lasso için koordinat inişi)
Girdi: $n \times p$ boyutlu $X$ matrisi, $y$ yanıtı, $\lambda > 0$ ağırlığı, bir $b$ başlangıcı ve bir $\varepsilon$ toleransı.
1. $r \leftarrow y - Xb$ ve her $j$ için $a_j \leftarrow \lVert x_j \rVert^2 / n$
2. bir tarama $m \le \varepsilon$ ile bitene kadar yineleyin:
3. | $m \leftarrow 0$
4. | $j = 1, \dots, p$ için:
5. | | $z \leftarrow x_j^{\mathsf T} r / n + a_j b_j$ ve $\delta \leftarrow S_\lambda(z)/a_j - b_j$
6. | | $r \leftarrow r - \delta x_j$, $b_j \leftarrow b_j + \delta$ ve $m \leftarrow \max(m, \lvert \delta \rvert)$
7. $b$'yi döndürün
:::

Algoritmayı `examples/C5/shrink/cd.go` içindeki `CD` yöntemi çalıştırır. İç adımı şudur:

```go file=examples/C5/shrink/cd.go region=lasso-cd
old := b[j]
z := dot(x, r)/n + q.Sq[j]*old // x_j^T r_j / n, with r_j the residual without the term of b_j
b[j] = Soft(z, lam) / q.Sq[j]  // the minimum of the objective along the coordinate j
if d := b[j] - old; d != 0 {
    for i := range r {
        r[i] -= x[i] * d // keep r = y - X b
    }
}
```

Her güncelleme $F$'yi yalnızca düşürebilir. Yöntem yakınsar, çünkü pürüzsüz olmayan $\lambda \lVert b \rVert_1$ kısmı, her biri bir koordinatın fonksiyonu olan fonksiyonların toplamıdır. P. Tseng, pürüzsüz bir fonksiyonla böyle bir toplamın toplamı biçimindeki dışbükey bir fonksiyon için devirli koordinat inişinin her limit noktasının bir minimum noktası olduğunu ispatladı [@tseng2001]. $X$'in rankı $p$ ise minimum noktası tektir ve yinelemeler ona yakınsar. $\lvert b_1 - b_2 \rvert$ gibi koordinatları birbirine bağlayan bir ceza için koordinat inişi, minimum noktası olmayan bir noktada durabilir.

## Şaraplar üzerinde hız

@fig:rgl-coordinate içindeki resim yöntemleri şaraplar üzerinde karşılaştırır. Boşluk, $b_0 = 0$'dan başlayıp $k$ taramadan sonraki $F(b_k) - F^*$ değeridir. Proksimal gradyan yöntemi $1/L$ adımını kullanır; burada $L = 3.09$, $X^{\mathsf T} X / n$'nin en büyük özdeğeridir. En küçük özdeğer 0.060'tır.

::: figure fig:rgl-coordinate {fig=c5-rgl-coordinate width=0.85}
Eğitim şarapları üzerinde lassonun, $b_0 = 0$'dan başlayıp $k$ taramadan sonraki $F(b_k) - F^*$ boşluğu, logaritmik ölçekte. $\lambda = 0.03$ (sürekli çizgi) ve $\lambda = 0.003$ (kesikli çizgi) ile koordinat inişi ve $\lambda = 0.003$ ile $1/L$ adımlı proksimal gradyan yöntemi (noktalı çizgi).
:::

$\lambda = 0.03$ için koordinat inişinin boşluğu 14 taramadan sonra $10^{-11}$'in altındadır. $\lambda = 0.003$ için yöntem daha yavaştır: daha çok katsayı sıfırdan farklıdır, bunların arasında korelasyonlu sabit asitlik ve yoğunluk çifti de vardır ve birindeki kesin adım, ötekindeki adımın bir kısmını geri alır. Boşluk 30 taramadan sonra $1.2 \cdot 10^{-9}$'dur ve 37 taramadan sonra $10^{-11}$'in altındadır. Adım başına maliyeti aynı olan proksimal gradyan yönteminin boşluğu ise 40 adımdan sonra hâlâ $10^{-4}$'ün üstündedir.

## Sıcak başlangıçlar

Nadiren tek bir ağırlık isteriz. Yol, çözümü 0 olan en küçük ağırlık $\lambda_{\max}$'tan (@sec:rgl-path) $\lambda_{\max}/1000$'e kadar inen, logaritmik ölçekte eşit aralıklı 100 ağırlıktan oluşan bir listedir. Her çözüm, @alg:prox-lasso-path algoritmasında olduğu gibi, bir önceki ağırlığın çözümünden başlar. Yakın ağırlıkların çözümleri de yakındır, bu yüzden her çözüm az sayıda tarama gerektirir. `cd.go` içindeki `Path` yöntemi bunu $10^{-12}$ toleransıyla yapar ve sonucu, 100 ağırlığın her birinde @eq:rgl-kkt koşulunu en çok $10^{-8}$ hatayla sağlar.

::: check chk:rgl-coordinate
1. Standartlaştırılmış sütunlar, $b = 0$ ve $\lambda = 0.1$ ile, $x_j^{\mathsf T} y / n = 0.3$ olan bir sütunun ilk güncellemesi nedir?
2. Güncelleme neden $x_j^{\mathsf T} r / n$'ye $a_j b_j$ ekler?
3. Sıcak başlangıç neden ince bir ağırlık ızgarasında kaba bir ızgaradakinden daha çok yardımcı olur?
:::
