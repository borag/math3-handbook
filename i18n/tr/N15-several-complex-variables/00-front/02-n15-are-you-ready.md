---
title: "Hazır mısınız?"
source: content/N15-several-complex-variables/00-front/02-n15-are-you-ready.md
source_hash: "53d1531f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N5 Karmaşık Analiz, N7 Fonksiyonel Analiz, G4 Manifoldlar, A7 Değişmeli Cebir ve A10 Homolojik Cebir kitaplarından kullandığı becerileri yoklar. Testte 15 soru vardır. Onları kalemle çözün. Çoğu kişiye yaklaşık 75 dakika gerekir. Cevaplar kitabın sonunda, @sec:n15-answers kısmındadır ve her cevap o beceriyi öğreten kısmın adını verir.

İlk 12 sorudan 10 veya daha fazlasını doğru cevapladıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, cevabının adını verdiği kısmı, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce okuyun. Soru 1, 2, 5, 6 ve 10 Bölüm 1 için gereklidir. Soru 3 ve 12 Bölüm 2 için, Soru 4 Bölüm 7 için gereklidir. Soru 7, 8 ve 9 Bölüm 5 için, Soru 11 ise Bölüm 11 için gereklidir.

Soru 13, 14 ve 15 yalnızca Bölüm 7-10 ile Kısım 12.7 ve 12.8 için gereklidir. İstediğiniz kitabın kilometre taşıysa onları sonraya bırakabilirsiniz.

## Bir karmaşık değişken

1. $f$ tam fonksiyonu bütün $z \in \mathbb{C}$ için $\lvert f(z) \rvert \le 5 + \lvert z \rvert^{3/2}$ eşitsizliğini sağlıyor. $f$'nin, derecesi en çok 1 olan bir polinom olduğunu gösterin.
2. $f$ fonksiyonu birim diskte holomorftur ve $k = 2, 3, 4, \ldots$ için $f\left(\frac1k\right) = 0$'dır. $f$ nedir? $g(z) = \sin \frac{\pi}{1 - z}$ fonksiyonu da birim diskte holomorftur. $g$'nin sonsuz çoklukta sıfırını bulun. $g$ neden sıfır fonksiyonu değildir?
3. $f$ fonksiyonu $0 < \lvert z \rvert < 1$ için holomorftur ve orada $\lvert f(z) \rvert \le \lvert z \rvert^{-1/2}$'dir. $f$'nin disk üzerinde holomorf bir fonksiyona genişlediğini gösterin.
4. $z^5 - 5z + 1$'in $\lvert z \rvert < 1$'de kaç sıfırı vardır? $\lvert z \rvert < 2$'de kaç sıfırı vardır? Bunları katlılıklarıyla sayın.
5. $f_1, f_2, \ldots$ fonksiyonları birim diskte holomorftur ve $\lvert f_m \rvert \le 1$'dir. Her $k \ge 2$ için $f_m\left(\frac1k\right)$ sayıları $m \to \infty$ iken 0'a yakınsıyor. Diskin her kompakt alt kümesi üzerinde düzgün olarak $f_m \to 0$ olduğunu gösterin.
6. $f(z) = z \bar z^2$ olsun. $\frac{\partial f}{\partial z}$ ve $\frac{\partial f}{\partial \bar z}$'yi hesaplayın. $f$ hangi noktalarda karmaşık türevlenebilirdir? $g$ holomorf ve sıfırsız olsun. $\log \lvert g \rvert$'nin harmonik olduğunu gösterin.

## Hilbert uzayları ve distribüsyonlar

7. $f \in L^2(0, 1)$ için $\ell(f) = \int_0^{1/2} f$ olsun. Bütün $f$'ler için $\ell(f) = \int_0^1 \bar g f$ olan $g$ fonksiyonunu ve $\ell$'nin normunu bulun. $L^2(0, 1)$'de $x$ fonksiyonuna en yakın sabit hangisidir ve $x$'e uzaklığı nedir?
8. Bir Hilbert uzayında $x_m$ vektörleri $x$'e zayıf yakınsıyor. $\lVert x \rVert \le \liminf \lVert x_m \rVert$ olduğunu gösterin. Birim vektörlerden oluşan ve 0'a zayıf yakınsayan bir dizi verin. Bir Hilbert uzayındaki hangi dizilerin zayıf yakınsak bir alt dizisi kesinlikle vardır?
9. $L^2(\mathbb{R})$'de $f_m \to f$ ve $f_m' \to g$ olsun; burada $f_m'$ distribüsyonlar anlamında türevdir. $f' = g$ olduğunu gösterin. Bu, $f \mapsto f'$ operatörünün hangi özelliğidir? $\lvert x \rvert$ distribüsyonunun birinci ve ikinci türevi nedir?

## Formlar ve manifoldlar

10. Orijini çıkarılmış düzlemde $\omega = \frac{x \, dy - y \, dx}{x^2 + y^2}$ olsun. $d\omega$'yı hesaplayın. $\omega$ bir fonksiyonun diferansiyeli midir?
11. $\int x \, dy \wedge dz$'yi, $\mathbb{R}^3$'ün, normali dışarı bakan birim küresi üzerinde bulun.
12. $K$ kümesi kompakttır, $U$, $\mathbb{R}^n$'de açıktır ve $K \subset U$'dur. $\mathbb{R}^n$ üzerinde, $K$ yakınında 1 ve $U$'nun kompakt bir alt kümesinin dışında 0 olan pürüzsüz bir fonksiyon neden vardır? $p$, $\mathbb{R}^n$ üzerinde pürüzsüz ve gerçek bir fonksiyon olsun. Hangi $c$ sayıları için $p = c$ kümesi, her noktasında $dp \ne 0$ olan pürüzsüz bir hiperyüzeydir?

## Halkalar ve demetler

13. $\mathfrak{m} = (x, y)$, $\mathbb{C}[[x, y]]$'nin maksimal ideali olsun. $x + y^2$ ve $y - x^3$, $\mathfrak{m}$'yi üretir mi? $x + y^2$ ve $x - y^2$ onu üretir mi?
14. $R = \mathbb{C}[x, y] / (y^2 - x^3)$ olsun. $R$'nin $\mathbb{C}[x]$'in sonlu bir genişlemesi olduğunu gösterin ve bir taban verin. $R$'nin boyutu nedir? $R$'nin hangi asal ideallerinin $\mathbb{C}[x]$ ile kesişimi $(x)$ idealidir?
15. $S^1$ çemberi üzerinde $\mathcal{C}$, karmaşık değerli sürekli fonksiyonların demeti ve $\mathcal{C}^*$, bunlardan sıfırsız olanların demeti olsun. Üstel fonksiyon hangi kısa tam diziyi verir? $S^1$ üzerindeki $z$ fonksiyonu sürekli bir fonksiyonun üsteli midir? Uzun tam dizi $H^1(S^1, \mathbb{Z})$ hakkında ne söyler?
