---
title: Özet
source: content/N1-calculus/06-intervals/summary.md
source_hash: "a16ccb6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Ara değer teoremi: $[a, b]$ üzerinde sürekli bir fonksiyon, $f(a)$ ile $f(b)$ arasındaki her değeri alır (@thm:intermediate-value). Bir aralığın görüntüsü bir aralıktır (@cor:int-image-interval).
- İkiye bölme yöntemi işaret değişimini korur ve her adımda aralığı yarıya böler (@alg:bisection). $n$ adım sonra aralığın uzunluğu $(b - a)/2^n$ olur ve orta noktasının bir köke uzaklığı en çok bu uzunluğun yarısıdır.
- Derecesi tek sayı olan her polinomun bir gerçek kökü vardır (@prop:odd-degree-root).
- $[a, b]$ aralığını $[a, b]$ içine gönderen her sürekli dönüşümün bir sabit noktası, yani $f(p) = p$ olan bir noktası vardır (@prop:fixed-point-interval).
- $f(0) = f(1)$ olan ve $[0, 1]$ üzerinde sürekli bir $f$ fonksiyonunun uzunluğu $\tfrac12$ olan yatay bir kirişi vardır (@prop:int-half-chord); her $n$ için uzunluğu $1/n$ olan bir yatay kirişi de vardır.
- $[a, b]$ üzerinde sürekli bir fonksiyon sınırlıdır (@lem:int-bounded) ve bir maksimumu ile bir minimumu vardır (@thm:extreme-value). Görüntüsü $[m, M]$ aralığıdır (@cor:int-image-closed). Teorem açık ya da sınırlı olmayan aralıklarda ve süreksiz fonksiyonlar için geçerli değildir.
- Tek bir $\delta$, $D$'nin bütün noktaları için aynı anda işe yarıyorsa $f$'ye $D$ üzerinde düzgün sürekli denir (@def:uniformly-continuous). $x_n - y_n \to 0$ ve $|f(x_n) - f(y_n)| \ge \varepsilon$ olan iki dizi, düzgün sürekliliğin bozulduğunu gösterir (@prop:int-not-uniform).
- Heine-Cantor: $[a, b]$ üzerinde sürekli bir fonksiyon düzgün süreklidir (@thm:heine-cantor).
- Bir aralık üzerinde sürekli ve birebir bir fonksiyon kesin monotondur (@prop:int-injective-monotone). Bir aralık üzerinde sürekli ve kesin monoton bir fonksiyonun tersi süreklidir (@thm:continuous-inverse). Böylece $\sqrt[n]{x}$ süreklidir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f^{-1}$ | birebir bir $f$ fonksiyonunun tersi | @sec:int-inverse |
| $\sqrt[n]{x}$ | $x \ge 0$ için $x$'in $n$. dereceden kökü, $x^n$'in tersi | @sec:int-inverse |
