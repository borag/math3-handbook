---
title: Notlar
source: content/T4-elliptic-curves/03-torsion/notes.md
source_hash: "f2236943"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Trygve Nagell 1935'te, $a$ ve $b$ tam sayı olmak üzere $y^2 = x^3 + ax + b$ eğrisi üzerindeki sonlu mertebeli bir rasyonel noktanın koordinatlarının tam sayı olduğunu ispatladı. Ayrıca $y = 0$ ya da $y^2$'nin $4a^3 + 27b^2$'yi böldüğünü de ispatladı [@nagell1935]. Élisabeth Lutz aynı teoremi 1937'de $p$-adik sayılar üzerinde çalışarak ispatladı [@lutz1937]. Paydaların büyüklüğüne göre yaptığı filtrasyon, @thm:tors-filtration teoremindeki filtrasyondur ve @exr:tors-lutz alıştırması onun yolunu izler.

Carl Ludwig Siegel 1929'da cinsi en az 1 olan bir eğrinin yalnızca sonlu sayıda tam sayı koordinatlı noktası olduğunu ispatladı [@siegel1929]. İspatı bu noktaların büyüklüğü için bir sınır vermez. $y^2 = x^3 + 17$ eğrisinin tam sayı koordinatlı noktaları, bütün tam sayı koordinatlı noktaları bulan yöntemler için klasik bir deneme örneğidir.

Daniel Kubert, Tate normal biçiminden yola çıkarak @thm:tors-mazur içindeki on beş grubun her biri için eğri aileleri yazdı [@kubert1976]. Barry Mazur 1977'de başka hiçbir grubun ortaya çıkmadığını ispatladı [@mazur1977]. İspatı, mertebesi $N$ olan bir noktası bulunan eğrileri parametrelendiren $X_1(N)$ modüler eğrilerinin rasyonel noktalarını inceler.

## Buradan nereye

Bölüm 4, $E(\mathbb{Q})$'nun sonlu üreteçli olduğunu söyleyen Mordell teoremini ispatlar. Böylece $E(\mathbb{Q}) \cong E(\mathbb{Q})_{\mathrm{tors}} \times \mathbb{Z}^r$ olur ve bu bölüm birinci çarpanı hesaplar. Bölüm 4'teki yükseklikler, @fig:tors-filtration içinde gösterildiği gibi, $nP$ noktasının paydalarının neden büyüdüğünü kesin biçimde açıklar.

Bölüm 6, @sec:tors-reduction kısmında kullanılan gruplar için $|\#\tilde{E}(\mathbb{F}_p) - p - 1| \leq 2\sqrt{p}$ biçimindeki Hasse sınırını ispatlar. Bölüm 8, $\mathbb{C}$ üzerindeki her eğrinin bir kafesten geldiğini gösterir. Bu, @sec:tors-division kısmındaki $\#E[n] = n^2$ sayımını tamamlar. Bölüm 9, $E[n]$ üzerine Weil eşleşmesini yerleştirir ve üzerindeki Galois etkisini inceler.

## Başka kitaplar

[@silvermantate2015, Bölüm 2], Nagell-Lutz teoremini aynı filtrasyonla ispatlar ve çok sayıda örnek verir. [@silverman2009, Bölüm VII], yerel cisimler üzerinde indirgemeyi ve $E_0 \supseteq E_1$ filtrasyonunu ele alır. [@silverman2009, Kısım VIII.7], Mazur teoremini ve Nagell-Lutz teoreminin uzun biçimini ifade eder. [@silverman2009, Bölüm IX], Siegel teoremini ispatlar.

Mathlib'de [@mathlib2026] bölme polinomları `WeierstrassCurve.ψ`, `WeierstrassCurve.φ` ve `WeierstrassCurve.ψ₂` olarak geçer. @prop:tors-order-two içindeki kübik ise `WeierstrassCurve.twoTorsionPolynomial` olarak geçer. Minimal denklemler ve iyi indirgeme, `WeierstrassCurve.IsMinimal` ve `WeierstrassCurve.HasGoodReduction` sınıflarıdır. Nagell-Lutz teoremi ve Mazur teoremi henüz Mathlib'de yoktur.

## Bağlantılar

A3, Bölüm 8, bir değişmeli grubun burulma alt grubunu tanımlar (@def:fab-torsion) ve sonlu değişmeli grupları sınıflandırır (@thm:fab-structure). Bu sınıflandırma @thm:tors-mazur içindeki grupları adlandırır. T1, Bölüm 10, @sec:tors-proof kısmında kullanılan $p$-adik değerlemeyi tanımlar (@def:cheb-valuation). N5, Bölüm 13, $\mathbb{C}$ üzerindeki eğriyi bir kafesten kurar (@prop:ell-torus-curve). Bu da $E[n] \cong (\mathbb{Z}/n\mathbb{Z})^2$ sonucunu verir.
