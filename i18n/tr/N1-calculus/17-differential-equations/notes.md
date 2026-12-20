---
title: Notlar
source: content/N1-calculus/17-differential-equations/notes.md
source_hash: "bce13f5b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Newton ve Leibniz, kalkülüsün başından beri diferansiyel denklemleri, çoğu zaman serilerle çözdüler. Euler, doğrusal denklemleri integrasyon çarpanıyla çözdü ve @sec:ode-euler kısmındaki yöntemi 1768 ile 1770 arasında yayımlanan *Institutiones calculi integralis* adlı eserinde anlattı [@oconnor1998e]. Uzun süre çözüm, bir formül demekti. Cauchy bunu 1820'lerdeki derslerinde değiştirdi: Euler çokgenlerinin bir çözüme yakınsadığını ispatladı. Bu, formülsüz bir varlık ispatıdır. Lipschitz 1868'de, bu ispatın işlediği @def:lipschitz tanımındaki koşulu buldu.

Émile Picard, ardışık yaklaşımlar yöntemini 1890'da kısmi türevli diferansiyel denklemler üzerine yazdığı uzun bir makalede yayımladı [@picard1890]. Ernst Lindelöf, yöntemi 1894'te birinci mertebeden denklemlere uyguladı ve yinelemelerin yakınsadığı aralığı genişletti [@lindelof1894]. Picard ile aynı yıl Giuseppe Peano, bir çözümün var olması için $f$'nin sürekli olmasının yeterli olduğunu ispatladı [@peano1890] ve birçok çözümü olan bir denklem verdi. Thomas Grönwall, eşitsizliğini 1919'da, çözümlerin bir parametreye bağlılığı üzerine yazdığı bir makalede ispatladı [@gronwall1919].

Pierre-François Verhulst, lojistik denklemi 1838'de, Fransa'nın, Belçika'nın ve başka ülkelerin nüfus artışı üzerine yazdığı kısa bir notta önerdi [@verhulst1838]. Karl Heun yöntemini 1900'de yayımladı. Carl Runge ve Wilhelm Kutta da aşağı yukarı aynı sıralarda @exr:ode-heun-order alıştırmasındaki daha yüksek mertebeden yöntemleri buldu.

## Buradan nereye

Çok değişkenli kalkülüs cildi $\mathbf y' = \mathbf f(x, \mathbf y)$ sistemlerini ele alır. Orada @thm:picard-lindelof için verilen ispat, sayıların yerine vektörlerle aynen işler. Bir vektör alanının akış çizgileri, böyle bir sistemin çözümleridir. A1, Bölüm 9'daki doğrusal cebir, $\mathbf x' = A\mathbf x$ doğrusal sistemlerini özvektörlerle çözer. Adi diferansiyel denklemler üzerine sonraki bir cilt maksimal çözümleri, kararlılığı, faz düzlemini ve sınır değer problemlerini inceler. Sayısal analiz üzerine bir cilt, Runge ve Kutta'nın yöntemlerini ve @pit:ode-euler-unstable içindeki katı denklemleri inceler. Mathlib'in Lean kütüphanesi Picard ve Lindelöf teoremini ve tekliği Grönwall eşitsizliği yoluyla ispatlar.

## Başka kitaplar

- Teschl, *Ordinary Differential Equations and Dynamical Systems* [@teschl2012]. Bölüm 2, Picard ve Lindelöf teoremini ve Peano teoremini ispatlar ve kitap nitel teoriyle devam eder. Ücretsiz bir sürümü yazarın web sayfasındadır.
- Hairer, Nørsett ve Wanner, *Solving Ordinary Differential Equations I* [@hairer1993]. Bölüm I, Newton ve Euler'den Picard ve Peano'ya kadar klasik teoriyi tarihiyle birlikte verir. Bölüm II, Heun yöntemini geliştiren Runge ve Kutta yöntemlerini ele alır.
