---
title: Bir gürültü tablosunun büyüklüğü
source: content/P8-high-dimensional-probability/06-random-matrices/01-rmn-opening.md
source_hash: "43c458bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$, tekil değerleri $s_1(A) \ge \cdots \ge s_n(A) \ge 0$ olan gerçek bir $m \times n$ matris olsun. $m < n$ için listeye sıfırlar ekleriz, böylece listenin her zaman $n$ üyesi olur. En büyükleri $\lVert A \rVert$ normudur. Tekil değer ayrışımının (@thm:svd) ortonormal tabanı $\lvert Ax \rvert^2 = \sum_k s_k(A)^2 y_k^2$ eşitliğini verir; burada $y_k$ sayıları $x$'in bu tabandaki koordinatlarıdır. Buna göre
$$ s_1(A) = \lVert A \rVert = \max_{\lvert x \rvert = 1} \lvert Ax \rvert , \qquad s_n(A) = \min_{\lvert x \rvert = 1} \lvert Ax \rvert . $$ {#eq:rmn-extreme}
Matris her uzunluğu bu iki sayı arasındaki bir çarpanla değiştirir.

::: example ex:rmn-signs (İşaretlerden oluşan bin satır)
$m = 1000$ ve $n = 250$ olsun, $A$'nın elemanları da bağımsız rastgele işaretler olsun. Bir $x$ birim vektörünü sabit tutalım. $Ax$'in koordinatları bağımsızdır; beklenen değerleri $0$, varyansları $1$, alt Gauss normları sınırlıdır (@eq:sgv-signs). Bu yüzden $\mathbb{P}\big( \big\lvert \lvert Ax \rvert - \sqrt m \big\rvert \ge t \big) \le 2e^{-ct^2}$ olur; burada $\sqrt m = 31.6$'dır (@eq:rvd-norm-tail). @fig:rmn-opening içindeki örneklemde $250$ rastgele birim vektör için uzunluklar $29.8$ ile $34.1$ arasındadır. Tekil değerler bu biçimde yoğunlaşmaz. $16.1$'den $47.0$'a uzanan aralığı doldururlar.

Aralığın uçları $\sqrt m - \sqrt n = 15.8$ ve $\sqrt m + \sqrt n = 47.4$ sayılarına yakındır. $100$ örneklemde $s_1(A)$ değeri $46.4$ ile $48.0$ arasında, $s_{250}(A)$ değeri $15.5$ ile $16.4$ arasında çıktı.
:::

$A$'ya bağlı olmayan bir yön $\sqrt m$ uzunluğunu görür. @eq:rmn-extreme içindeki maksimum, $A$'ya bağlı olan yönler üzerinden de alınır ve örnekte yaklaşık $\sqrt n$ kadar daha büyüktür. Bir yön için bir sınır, sonsuz sayıda yön için nasıl bir sınır verebilir?

Yaklaşık $e^{Cn}$ noktalı sonlu bir küme, kürenin her noktasına yaklaşır ve $\lvert Ax \rvert$ yakın noktalar arasında az değişir. Birleşim sınırı için, bir yöne ait kuyruk $e^{Cn}$ sayısını yenmelidir. Bir $e^{-t^2}$ Gauss kuyruğu bunu $t = C \sqrt n$ için yapar; bu, @fig:rmn-opening içindeki sapmanın büyüklüğüdür.

::: check chk:rmn-opening
1. Bir $m \times n$ matrisin bütün elemanları aynı rastgele işarete eşit olsun. Tekil değerleri nelerdir?
2. @ex:rmn-signs içindeki matris için $\sum_k s_k(A)^2 = \lVert A \rVert_F^2$ olur. Bu sayı kaçtır ve $s_k(A)^2$ sayılarının ortalamasının karekökü kaçtır?
:::
