---
title: İnce kümeleri ölçmek
source: content/N6-measure/13-hausdorff/01-haus-thin.md
source_hash: "39e00733"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:haus-opening içindeki üç hesabı, şekildeki sayıların yerine $k$ parça alarak yapalım. Her küme için onu çapları $d_j$ olan küçük $U_1, U_2, \dots$ kümeleriyle örtelim ve $s \ge 0$ üssü için $\sum_j d_j^{\,s}$ toplamına bakalım.

Çeyrek çember. Onu $\pi/(2k)$ açılı $k$ yaya bölelim. Her yay, çapı kendi kirişi olan diskin içinde kalır. Kirişin uzunluğu $2 \sin(\pi/(4k))$'dır. Böylece
$$ \sum_j d_j = 2k \sin\frac{\pi}{4k} \to \frac{\pi}{2}, \qquad \sum_j d_j^{\,2} = 4k \sin^2 \frac{\pi}{4k} \to 0 . $$
$s = 1$ ile toplamlar yayın uzunluğuna, $s = 2$ ile yayın alanı olan $0$'a yakınsar.

Kare. Birim kareyi kenarı $1/k$ ve çapı $\sqrt2/k$ olan $k^2$ kareye bölelim. O zaman her $k$ için $\sum_j d_j^{\,2} = k^2 \cdot 2/k^2 = 2$ olur, oysa $\sum_j d_j = \sqrt2 \, k \to \infty$. $s > 2$ için $2^{s/2} k^{2 - s}$ toplamı $0$'a yakınsar.

Cantor kümesi. @def:cpt-cantor-set tanımındaki $C_k$ aşaması, uzunluğu $3^{-k}$ olan $2^k$ aralık içerir ve bu aralıklar Cantor kümesi $C$'yi örter. Böylece
$$ \sum_j d_j^{\,s} = 2^k \, 3^{-ks} = \big( 2 \cdot 3^{-s} \big)^k . $$
Bu toplam, $2 \cdot 3^{-s} > 1$ ise sonsuza ıraksar, $2 \cdot 3^{-s} < 1$ ise $0$'a yakınsar. İki durum $3^s = 2$ noktasında, yani $s = \log 2/\log 3 \approx 0.6309$ değerinde buluşur. Orada her toplam $1$'dir.

Demek ki her kümenin, toplamlarının ne sonsuza ıraksadığı ne de $0$'a yakınsadığı tek bir üssü vardır: yay için $1$, kare için $2$, Cantor kümesi için $\log 2/\log 3$. Hausdorff boyutu bunu kesin hâle getirir. Bu akıl yürütmede bir boşluk var: her $k$ için yalnızca bir örtü kullandık ve daha akıllıca seçilmiş bir örtü daha küçük toplamlar verebilir. Bu yüzden örtüler yalnızca üst sınırlar verir. Alt sınır için her örtü için geçerli bir akıl yürütme gerekir ve @sec:haus-self-similar kısmı bir tane verir.

::: check chk:haus-thin
1. $C$'nin $C_k$ ile örtüsü için $\sum_j d_j$ değerini bulun. Limiti, Bölüm 3'teki hangi olguyla uyuşuyor?
2. $[0, 1]$ aralığını uzunluğu $1/k$ olan $k$ aralıkla örtün. $s = \frac12$, $1$ ve $2$ için $\sum_j d_j^{\,s}$ değerini ve limitlerini bulun.
3. Bu kısımdaki örtüler neden yalnızca üst sınırlar verir?
:::
