---
title: Hazır mısınız?
source: content/N3-real-analysis/00-front/02-n3-are-you-ready.md
source_hash: "90cf1250"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N1 Analiz ve F1 İspatlar kitaplarından kullandığı becerileri denetler. 15 soru içerir. Soruları kalemle çözün, bilgisayar kullanmayın. Çoğu kişi için yaklaşık 40 dakika yeter. Cevaplar kitabın sonunda, @sec:n3-answers kısmındadır ve her cevap, o beceriyi öğreten N1 ya da F1 kısmının adını verir.

12 ya da daha fazla soruya doğru cevap verirseniz Bölüm 1'den başlayın. Bir soruyu yapamazsanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce cevabında adı geçen kısmı okuyun. Soru 1 ile 4 arası, 11 ve 12, Bölüm 1'den başlayarak gerekir. Soru 5 ile 7 arası, Bölüm 4 ile 6 arası ve Bölüm 11 için gerekir. Soru 8 ile 10 arası, Bölüm 7 ve Bölüm 12 ile 14 arası için gerekir. Soru 13, Bölüm 3 için gerekir; soru 14 ve 15, Bölüm 4, 9 ve 13 için gerekir.

## Sayılar ve diziler

1. $A = \{1 - 1/n : n = 1, 2, 3, \dots\}$ olsun. $\sup A$ ve $\inf A$ değerlerini bulun ve $\sup A$ için bulduğunuz değeri tanımdan ispatlayın. $A$'nın en büyük bir elemanı var mıdır?
2. $\varepsilon$ ve $N$ kullanarak $\frac{2n + 1}{n + 3} \to 2$ olduğunu ispatlayın.
3. Gerçek sayıların bir Cauchy dizisinin sınırlı olduğunu gösterin. $s_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$ dizisi bir Cauchy dizisi midir?
4. Bolzano-Weierstrass teoremini ifade edin. Sonra $x_n = (-1)^n + 1/n$ dizisinin yakınsak bir alt dizisini ve bu alt dizinin limitini bulun.

## Süreklilik ve türevler

5. $x^3 + x - 1 = 0$ denkleminin tek bir gerçek çözümü olduğunu ve bu çözümün $[0, 1]$ aralığında yer aldığını gösterin. Hangi teoremi kullanıyorsunuz?
6. $f(x) = x^2$ fonksiyonu $[0, 1]$ üzerinde düzgün sürekli midir? $\mathbb{R}$ üzerinde düzgün sürekli midir? İlk soru için her $\varepsilon$ değerine karşılık bir $\delta$ verin.
7. Ortalama değer teoremini kullanarak her gerçek $x$ ve $y$ için $|\sin x - \sin y| \le |x - y|$ olduğunu ispatlayın.

## Fonksiyonların integralleri ve serileri

8. $[0, 1]$ üzerinde $f(x) = x$ olsun ve $[0, 1]$ aralığını eşit uzunlukta $n$ aralığa bölün. Bu bölüntü için $f$'nin üst toplamını ve alt toplamını hesaplayın. Sonra $f$'nin integrallenebilir olduğunu ve integralinin $\frac{1}{2}$ olduğunu gösterin.
9. $f_n(x) = x^n$ dizisinin $[0, 1]$'in her noktasında yakınsadığını ama $[0, 1]$ üzerinde düzgün yakınsamadığını gösterin. Sonra $\sum_{n \ge 1} \frac{\sin nx}{n^2}$ serisinin $\mathbb{R}$ üzerinde düzgün yakınsadığını gösterin.
10. $\sum_{n \ge 0} \frac{x^n}{2^n}$ ve $\sum_{n \ge 0} n! \, x^n$ serilerinin yakınsaklık yarıçapını bulun.

## Mantık, kümeler ve fonksiyonlar

11. Şu önermenin değillemesini, hiçbir niceleyicinin önünde “değil” olmayacak biçimde yazın: her $\varepsilon > 0$ için, $|x - a| < \delta$ olan her $x$ için $|f(x) - f(a)| < \varepsilon$ olacak biçimde bir $\delta > 0$ vardır.
12. $\mathbb{R}$ üzerinde $f(x) = x^2$ olsun. $f([-1, 2])$, $f^{-1}([1, 4])$ ve $f^{-1}((-\infty, 0))$ kümelerini bulun. Her $B \subseteq \mathbb{R}$ kümesi için $f(f^{-1}(B)) = B$ midir?
13. Gerçek sayı dizileri kümesinde, $a_n - b_n \to 0$ olduğunda $(a_n) \sim (b_n)$ diyelim. $\sim$ bağıntısının bir denklik bağıntısı olduğunu ispatlayın.
14. Rasyonel sayılar kümesi $\mathbb{Q}$'nun sayılabilir olduğunu ispatlayın.
15. Köşegen yöntemini kullanarak değerleri $\{0, 1\}$ kümesinde olan bütün dizilerin kümesinin sayılabilir olmadığını gösterin.
