---
title: "Hazır mısınız?"
source: content/N16-ergodic-theory/00-front/02-n16-are-you-ready.md
source_hash: "aedc3050"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N6 Ölçü ve İntegral, N7 Fonksiyonel Analiz, N10 Dinamik Sistemler ve P3 Olasılık Teorisi kitaplarından kullandığı becerileri kontrol eder. Testte 15 soru var. Kalemle çözün, bilgisayar kullanmayın. Çoğu kişinin yaklaşık 60 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:n16-answers içinde yer alır ve her cevap, o beceriyi öğreten kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının belirttiği kısmı okuyun. 2, 4, 7, 10, 12 ve 14. sorular Bölüm 1'den itibaren gerekir. 15. soru Bölüm 2 için, 1, 3, 5, 6 ve 13. sorular Bölüm 3 için gerekir. 9. soru Bölüm 4 için, 8. soru Bölüm 5 için, 11. soru Bölüm 8 için gerekir.

## Ölçü ve integral

Burada $m$, $[0, 1)$ üzerindeki Lebesgue ölçüsüdür.

1. $A_1, A_2, \ldots$, $[0, 1)$'in $\sum m(A_n) < \infty$ olan ölçülebilir alt kümeleri olsun. Tipik bir $x$ noktası bu kümelerin kaçındadır? $m(A_n) = 1/n$ olan öyle $A_n$ kümeleri verin ki $[0, 1)$'in her noktası bunların sonsuz tanesinde olsun.
2. $[0, 1)$ üzerinde $T(x) = 2x \bmod 1$ olsun. $m$'nin $T$ altındaki görüntüsünü bulun. Bunu yalnızca aralıkların ölçüleriyle yapabilirsiniz. Aralıkların yeterli olduğunu hangi teorem söyler?
3. $[0, 1)$ üzerinde $f_n = n\,1_{(0, 1/n)}$ olsun. Her $x$ için $\lim_n f_n(x)$ limitini ve $\lim_n \int f_n \, dm$ limitini bulun. Baskın yakınsaklık teoreminin hangi varsayımı bozulur? Fatou lemması burada ne söyler?
4. $\nu$, $[0, 1)$ üzerinde $m$'ye göre yoğunluğu $\frac{1}{(1 + x)\log 2}$ olan ölçü olsun. $\nu$'nün, sıfır ölçülü kümeleri $m$'ninkilerle aynı olan bir olasılık ölçüsü olduğunu gösterin. $m$'nin $\nu$'ye göre yoğunluğunu bulun.
5. Lebesgue ölçüsüyle birim kare üzerinde $f(x, y) = x + y^2$ olsun. Birinci koordinat verildiğinde $f$'nin koşullu beklenen değerini bulun. Karenin, ölçüsü pozitif olan sonlu sayıda kümeye bir bölüntüsü verildiğinde bir fonksiyonun koşullu beklenen değeri nedir?

## Fonksiyonel analiz

6. $P$, bir Hilbert uzayının kapalı bir $M$ alt uzayı üzerine ortogonal izdüşümü olsun. Bütün $f$ ve $g$ için $\langle Pf, g \rangle = \langle f, Pg \rangle$ olduğunu gösterin. Bir $\mu$ olasılık ölçüsünün $L^2$ uzayında, $M$ sabit fonksiyonların uzayıysa $Pf$ nedir?
7. $f \in L^2[0, 1)$ hemen hemen her $x$ için $f(x + \frac{1}{3} \bmod 1) = f(x)$ eşitliğini sağlasın. $f$'nin hangi Fourier katsayıları 0'dan farklı olabilir? $\frac{1}{3}$ sayısının yerine irrasyonel bir sayı konursa $f$ için ne çıkar?
8. $\delta_a$, $a$ noktasındaki nokta kütlesi olmak üzere $\mu_n = \frac{1}{n}\sum_{k = 0}^{n - 1} \delta_{k/n}$ olsun. $\mu_n$, zayıf-yıldız topolojide $[0, 1]$ üzerindeki hangi ölçüye yakınsar? $[0, 1]$ üzerindeki her olasılık ölçüsü dizisi için yakınsak bir alt diziyi hangi teorem verir?
9. $L^2[0, 1)$ üzerinde $Kf(x) = \int_0^1 \cos(2\pi(x - y))\,f(y) \, dy$ olsun. $K$'nin 0 olmayan bütün özdeğerlerini özuzaylarıyla birlikte bulun. Kompakt bir operatörün bir $\lambda \ne 0$ özdeğerinin özuzayı neden sonlu boyutludur?

## Olasılık

10. Hilesiz bir madenî parayı tekrar tekrar atın. Şu iki olaydan hangisi bir kuyruk olayıdır: “1 sembolü sonsuz kez gelir” ya da “ilk 1, sıra numarası tek sayı olan bir yerde gelir”? Her birinin olasılığını bulun. Kolmogorov 0-1 yasası ne söyler?
11. $f \in L^1[0, 1)$ olsun ve $f_n(x)$, $f$'nin, uzunluğu $2^{-n}$ olan ve $x$'i içeren dyadik aralık üzerindeki ortalaması olsun. $f_n$ hangi iki anlamda $f$'ye yakınsar? $f$, pozitif ölçülü bir $A$ kümesinin gösterge fonksiyonu olsun. Bu, $A$'nın küçük dyadik aralıklardaki oranı hakkında ne söyler?
12. 0 ve 1 durumları üzerindeki bir Markov zincirinin matrisinin satırları $(0.7, 0.3)$ ve $(0.6, 0.4)$'tür. Her satır, zincirin bir adıma başladığı duruma aittir. Durağan dağılımını bulun. Zincir bu dağılımla başlarsa $0, 1, 0$ yolunun olasılığı nedir?

## Dinamik sistemler

13. $\alpha$ irrasyonel ve $f(x) = \cos 2\pi x$ olsun. Her $x$ için şunu gösterin:
$$ \left| \frac{1}{N}\sum_{n = 0}^{N - 1} f(x + n\alpha) \right| \le \frac{1}{N\,|\sin \pi\alpha|} $$
Bu, $\alpha$ kadar dönmenin yörüngeleri boyunca $f$'nin ortalamaları hakkında ne söyler?
14. $\sigma$, 0 ve 1 sembollerinin iki yönlü dizileri üzerindeki kaydırma olsun. $\sigma^n x = x$ eşitliğini kaç nokta sağlar? Yörüngesi yoğun olan bir nokta betimleyin. Uzunluğu 1, 2, 3, 4 ve 5 olan kaçar kelimede yan yana iki 1 sembolü yoktur ve kaydırmanın bu özelliği taşıyan diziler üzerindeki topolojik entropisi nedir?
15. Çember üzerinde $T(x) = 2x \bmod 1$ olsun. $0$, $\frac{1}{4}$ ve $\frac{1}{3}$ noktalarından hangileri tekrarlayan noktadır? $T$'nin tam olarak iki noktalı bir minimal kümesini verin.
