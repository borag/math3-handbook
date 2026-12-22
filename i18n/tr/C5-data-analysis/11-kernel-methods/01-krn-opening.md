---
title: "Eğri bir sınır"
source: content/C5-data-analysis/11-kernel-methods/01-krn-opening.md
source_hash: "a2defecf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:krn-opening içindeki halkalar simüle edilmiş veridir; okuduysanız, Bölüm 7'nin @fig:kmc-rings içindeki halkalarıyla aynı programla ve aynı tohumla üretilmiştir. Her halkanın 1 ya da 3 yarıçapında 150 noktası vardır ve yarıçapa standart sapması 0.1 olan normal bir gürültü eklenmiştir. İç halkanın $x_i \in \mathbb{R}^2$ noktalarına $y_i = +1$, dış halkanınkilere $y_i = -1$ etiketini veririz. 20261224 tohumuyla çekilen 300 noktalık ikinci bir çekiliş test verisi olarak kullanılır.

## Hiçbir doğru halkaları ayırmaz

Doğrusal bir sınıflandırıcı, $x$'in etiketini $\langle w, x \rangle + \beta$'nın işaretiyle öngörür. Dış halkanın noktaları iç halkanın her yanındadır ve açıda 0.2'den geniş hiçbir boşluk yoktur. Bu yüzden dış halkanın dışbükey örtüsü, başlangıç noktası merkezli 2.69 yarıçaplı diski ve onunla birlikte bütün iç halkayı içerir. Bir doğrunun bütün dış noktaları bir yanında bulundurduğunu varsayalım. O yan dışbükey bir kümedir, dolayısıyla dış halkanın dışbükey örtüsünü ve onunla birlikte iç halkayı içerirdi. Demek ki hiçbir doğru halkaları ayırmaz ve her doğrusal sınıflandırıcı birçok noktayı yanlış yerleştirir. C4'ün yumuşak marjinli destek vektör makinesi (@eq:ldual-soft-margin), $C = 10$ ile 300 test noktasında 104 hata yapar.

## Üçüncü bir koordinat

Her noktayı üç koordinata gönderin:
$$ \varphi(x_1, x_2) = (x_1, \; x_2, \; x_1^2 + x_2^2) . $$ {#eq:krn-lift}
Üçüncü koordinat, başlangıç noktasına uzaklığın karesidir. Simüle edilmiş veride bu değer iç halkada en çok 1.75, dış halkada en az 7.31'dir. Demek ki 4 yüksekliğindeki düzlem kaldırılmış halkaları ayırır: $z = \varphi(x)$'in $4 - z_3$ doğrusal fonksiyonu iç halkada pozitif, dış halkada negatiftir. Düzlemde bu fonksiyon $4 - x_1^2 - x_2^2$'dir ve sıfır kümesi @fig:krn-opening içindeki 2 yarıçaplı çemberdir.

$\varphi$ gibi, veriden bir iç çarpım uzayına giden bir dönüşüme **öznitelik dönüşümü** (feature map), bu uzaya da öznitelik uzayı denir. Öznitelik uzayında doğrusal bir yöntem, düzlemde doğrusal olmayan bir yöntemdir. Bedeli boyuttur. $p$ değişkenli, derecesi en çok 2 olan tek terimliler şimdiden $(p + 1)(p + 2)/2$ koordinat, derecesi en çok $d$ olan tek terimliler ise $\binom{p + d}{d}$ koordinat verir.

## Yalnızca iç çarpımlar

@prop:ldual-svm-dual önermesindeki, destek vektör makinesinin duali, noktaları yalnızca $\langle x_k, x_l \rangle$ iç çarpımları aracılığıyla kullanır; sınıflandırıcısı $\sum_k \lambda_k y_k \langle x_k, x \rangle + \beta$ da öyledir. Bölüm 3'ün temel bileşenleri, merkezlenmiş noktaların Gram matrisinden hesaplanabilir (@prop:eym-gram-trick). İki yöntemden birini noktaların yerine $\varphi(x_1), \dots, \varphi(x_n)$ üzerinde çalıştırın; o zaman yöntem yalnızca şu sayıları gerektirir:
$$ k(x, y) = \langle \varphi(x), \varphi(y) \rangle . $$
@eq:krn-lift dönüşümü için bu, $k(x, y) = \langle x, y \rangle + \lVert x \rVert^2 \lVert y \rVert^2$'dir ve maliyeti yaklaşık olarak $\langle x, y \rangle$'ninki kadardır. $\varphi$'nin koordinatları hiç görünmez.

Doğrusal bir yöntemin, bir öznitelik uzayında, onun koordinatları olmadan çalışması için iç çarpımın yerine bir $k$ fonksiyonunun kullanılmasına **çekirdek hilesi** (kernel trick) denir. Hile, $k$ ucuz olduğu sürece, yüksek ya da sonsuz boyutlu bir öznitelik uzayına izin verir. @sec:krn-kernels kısmındaki $\exp(-\lVert x - y \rVert^2 / (2 \sigma^2))$ Gauss çekirdeği böyle bir fonksiyondur. Öznitelik uzayının boyutu sonsuzdur ve destek vektör makinesi test halkalarında hiç hata yapmaz (@sec:krn-svm). @sec:krn-kernels ve @sec:krn-rkhs, hangi $k$ fonksiyonlarının bir öznitelik dönüşümünün iç çarpımı olduğunu bulur; @sec:krn-representer ise sonsuz boyutlu bir uzaydaki bir yöntemin yine de yalnızca sonlu sayıda sayı gerektirdiğini gösterir.

::: check chk:krn-opening
1. $x = (1, 2)$ ve $y = (0, -1)$ için $\varphi(x)$'i bulun ve $\langle \varphi(x), \varphi(y) \rangle = \langle x, y \rangle + \lVert x \rVert^2 \lVert y \rVert^2$ olduğunu kontrol edin.
2. $z = \varphi(x)$'in $6 - z_3$ doğrusal fonksiyonunun sıfır kümesi düzlemdeki hangi çemberdir? Bu çember de simüle edilmiş halkaları ayırır mı?
3. 10 değişkenli, derecesi en çok 3 olan kaç tek terimli vardır?
:::
