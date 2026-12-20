---
title: Hazır mısınız?
source: content/N5-complex-analysis/00-front/02-n5-are-you-ready.md
source_hash: "922fc0e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N1 Analiz, N2 Çok Değişkenli Analiz ve N3 Gerçel Analiz kitaplarından kullandığı becerileri yoklar. 15 soru içerir. Kalemle ve bilgisayarsız çözün. Çoğu kişi yaklaşık 45 dakikada bitirir. Cevaplar kitabın sonunda, @sec:n5-answers içinde yer alır ve her cevap, o beceriyi öğreten N1, N2 ya da N3 kısmını adıyla verir.

En az 12 soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitapta o beceriye ihtiyaç duyan bölüme gelmeden önce cevabın adını verdiği kısmı okuyun. Soru 8 ile 10 arası, 12 ve 13 Bölüm 1'den itibaren gereklidir. Soru 1 ile 3 arası, 6 ve 7 Bölüm 2 ve 4 için gereklidir. Soru 14 ve 15 Bölüm 3 için gereklidir. Soru 4 ve 5 Bölüm 6 ve 12 için, Soru 11 ise Bölüm 10 için gereklidir.

## Seriler ve integraller

1. $\sum_{n \ge 1} \frac{n^2 x^n}{3^n}$ serisinin ve $\sum_{n \ge 0} \frac{x^n}{n!}$ serisinin yakınsaklık yarıçapını bulun.
2. $\sin x$ ve $\cos x$ fonksiyonlarının 0 çevresindeki kuvvet serilerini yazın. $\sin x$ serisini terim terim türetin ve $\cos x$ serisini elde ettiğinizi gösterin. Terim terim türetmeye hangi teorem izin verir?
3. $\sum_{n \ge 1} \frac{1}{n^2}$ serisinin yakınsadığını gösterin. $\sum_{n \ge 1} \frac{(-1)^n}{n}$ serisinin yakınsadığını ama mutlak yakınsak olmadığını gösterin.
4. Şu has olmayan integrallerden hangilerinin yakınsadığına karar verin ve yakınsayanların değerini bulun: $\int_0^\infty e^{-x} \, dx$, $\int_1^\infty \frac{dx}{x}$ ve $\int_0^\infty \frac{dx}{1 + x^2}$.
5. Gama fonksiyonu, $x > 0$ için $\Gamma(x) = \int_0^\infty t^{x - 1} e^{-t} \, dt$ ile verilir. $\Gamma(1)$ değerini hesaplayın. Bir kısmi integrasyonla $\Gamma(x + 1) = x \, \Gamma(x)$ olduğunu gösterin ve $\Gamma(n + 1) = n!$ sonucunu çıkarın.

## Düzgün yakınsaklık

6. $\sum_{n \ge 1} \frac{x^n}{n^2}$ serisinin $[-1, 1]$ üzerinde düzgün yakınsadığını ve toplamının orada sürekli olduğunu gösterin.
7. $[0, 1]$ üzerinde $f_n(x) = n x e^{-n x}$ olsun. Her $x$ için $f_n(x) \to 0$ olduğunu ama $[0, 1]$ üzerinde düzgün yakınsamadığını gösterin. $0 < a < 1$ olan bir $a$ sayısı için $f_n$, $[a, 1]$ üzerinde düzgün yakınsar mı?

## Metrik uzaylar

8. $\mathbb{R}^2$'nin şu alt kümelerinden hangileri açık, hangileri kapalı, hangileri kompakttır? $\{(x, y) : x^2 + y^2 < 1\}$ kümesi, $\{(x, y) : x^2 + y^2 \le 1\}$ kümesi, $\{(x, y) : y = 0\}$ doğrusu ve $\{(x, y) : 0 < x \le 1\}$ şeridi.
9. Kompakt bir metrik uzay üzerindeki sürekli bir gerçek fonksiyonun en büyük değeri hakkındaki teoremi yazın. Sonra $\mathbb{R}^2$'nin açık birim diski üzerinde sınırlı olmayan sürekli bir fonksiyon verin.
10. $\{p \in \mathbb{R}^2 : 1 < |p| < 2\}$ halkasının yol bağlantılı olduğunu gösterin. $y = 0$ doğrusu çıkarılmış $\mathbb{R}^2$'nin bağlantılı olmadığını gösterin.
11. $[0, \pi]$ üzerinde $f_n(x) = \sin(n x)$ olsun. $\{f_n\}$ ailesi sınırlı mıdır? Eş sürekli midir? $f_n$ dizisinin $[0, \pi]$ üzerinde düzgün yakınsayan bir alt dizisi var mıdır?

## Düzlemde analiz

12. $F(x, y) = (x^2 - y^2, 2xy)$ fonksiyonunun Jacobi matrisini ve Jacobi determinantını bulun.
13. $u(x, y) = x^2 - y^2$ ve $v(x, y) = e^x \cos y$ fonksiyonlarının $\mathbb{R}^2$ üzerinde harmonik olduğunu gösterin.
14. $C$, saat yönünün tersine bir kez dolaşılan birim çember olmak üzere $\int_C (-y \, dx + x \, dy)$ eğrisel integralini hesaplayın. Sonra cevabı Green teoremi ile kontrol edin.
15. Orijin çıkarılmış $\mathbb{R}^2$ üzerinde $\mathbf{F}(x, y) = \left( \frac{-y}{x^2 + y^2}, \frac{x}{x^2 + y^2} \right)$ olsun. $\mathbf{F}$'nin, orijin merkezli 2 yarıçaplı çember boyunca, saat yönünün tersine bir kez dolaşılarak alınan eğrisel integralini hesaplayın. $(3, 0)$ merkezli 1 yarıçaplı çember boyunca eğrisel integral kaçtır ve neden?
