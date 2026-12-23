---
title: "Hazır mısınız?"
source: content/G12-lie-groups/00-front/02-g12-are-you-ready.md
source_hash: "810daee0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın G4 Manifoldlar, G5 Cebirsel Topoloji, A9 Lie Cebirleri, N6 Ölçü ve N7 Fonksiyonel Analiz kitaplarından kullandığı becerileri denetler. 16 sorusu vardır. Soruları kalemle ve bilgisayar kullanmadan çözün. Çoğu kişi için yaklaşık 70 dakika gerekir. Cevaplar kitabın sonunda, @sec:g12-answers kısmındadır ve her cevap, o beceriyi öğreten kısmın adını verir.

13 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1'den başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabın adını verdiği kısmı okuyun. Soru 1, 2 ve 5 ile soru 9'daki Killing formu Bölüm 1 için, soru 3 Bölüm 2 için gerekir. Soru 4 ve 8 Bölüm 3 için, soru 6 ve 7 ile soru 5'teki yüzeyler Bölüm 4 için gerekir. Soru 13 ve 14 Bölüm 5 için, soru 9'daki tensör çarpımı Bölüm 6 için, soru 15 ve 16 Bölüm 7 için gerekir. Soru 10 ve 11 Bölüm 8 için, soru 12 Bölüm 9 için gerekir.

## Manifoldlar ve Lie grupları

1. $SU(2)$'nin Lie cebirinin matrislerini betimleyin ve cebirin boyutunu bulun. $X$ ve $Y$ bu cebirin içindeyse $XY - YX$'in de onun içinde olduğunu bir hesapla gösterin. $SU(3)$'ün boyutu nedir?
2. $H = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ ve $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ olsun. $s \ne 0$ için $e^{sH}e^{tN}$ ve $e^{sH + tN}$'yi hesaplayın. $s = t = 1$ için bunlar eşit midir? Cevabı hangi parantez açıklar?
3. Bütün $F \colon U(1) \to U(1)$ pürüzsüz homomorfizmalarını bulun. Bunların her biri için $F^{-1}(z)$'deki noktaların sayısını ve $F$'nin derecesini bulun.
4. $SU(3)$ grubu, $\mathbb{C}^3$'ün $S^5$ birim küresi üzerinde etki eder. $e_3$'ü hangi alt grup sabit bırakır? Etkinin geçişli olduğunu gösterin. Homojen uzaylar teoremi ne söyler ve boyutlar hakkında ne söyler?
5. $\mathbb{R}^3$ üzerinde $X = \partial_x - \frac{y}{2} \, \partial_z$, $Y = \partial_y + \frac{x}{2} \, \partial_z$ ve $Z = \partial_z$ olsun. $[X, Y]$ ve $[X, Z]$'yi hesaplayın. Orijinden geçen ve her noktasında $X$ ve $Y$'ye teğet olan bir yüzey var mıdır? $X$ ve $Z$ için var mıdır?

## Temel grup ve örtüler

6. $S^1 \times S^3$'ün ve $\mathbb{R}P^3$'ün temel gruplarını ve her birinin evrensel örtüsünü bulun. Bu iki uzayın her birinin, izomorfizma farkıyla, kaç tane bağlantılı iki yapraklı örtüsü vardır?
7. $p \colon S^3 \to \mathbb{R}P^3$, $x$ ile $-x$'i özdeşleştiren örtü olsun. $p \circ f$'nin birim dönüşüm olduğu sürekli bir $f \colon \mathbb{R}P^3 \to S^3$ dönüşümü var mıdır? Her sürekli $S^2 \to \mathbb{R}P^3$ dönüşümü $S^3$'e yükselir mi?
8. $f \colon S^1 \times S^1 \to S^1$, $f(z, w) = z^2w^3$ dönüşümü olsun. Bu dönüşüm temel gruplar üzerinde hangi homomorfizmayı indükler? Bu homomorfizma örten midir ve çekirdeği nedir?

## Yarı basit Lie cebirleri

9. $h, e, f$, $\mathfrak{sl}(2, \mathbb{C})$'nin $[h, e] = 2e$, $[h, f] = -2f$ ve $[e, f] = h$ olan alışılmış tabanı olsun. $\kappa$ Killing formu için $\kappa(h, h)$ ve $\kappa(e, f)$'yi hesaplayın. $\kappa$'nın işareti $ih$'nin gerçek katları üzerinde nedir, $e - f$'ninkiler üzerinde nedir? Boyutları 2 ve 3 olan indirgenemez modüllerin tensör çarpımı nasıl ayrılır?
10. $\mathfrak{h}$, izi 0 olan $\operatorname{diag}(a_1, a_2, a_3)$ köşegen matrislerinin cebiri olsun. $\mathfrak{sl}(3, \mathbb{C})$'nin $\mathfrak{h}$'ye göre köklerini ve bunların kök uzaylarını bulun. $\alpha = a_1 - a_2$'nin eş kökü $\mathfrak{h}$'nin hangi elemanıdır? $a_2 - a_3$ kökünün onun üzerindeki değeri nedir?
11. Soru 10'daki $\alpha = a_1 - a_2$ kökünün $s_\alpha$ yansıması $\operatorname{diag}(a_1, a_2, a_3)$ üzerinde nasıl etki eder? Bütün köklerin yansımaları hangi grubu üretir? Kökler $a_1 + a_2 + a_3 = 0$ gerçek düzlemini kaç odaya böler ve grubun kaç elemanı verilen bir odayı verilen başka bir odaya götürür?
12. $\mathfrak{sl}(3, \mathbb{C})$'nin indirgenemez bir modülünün $\lambda$ en yüksek ağırlığının, $a_1 - a_2$ ve $a_2 - a_3$'ün eş kökleri üzerindeki değerleri $p$ ve $q$'dur. Modülün boyutunu Weyl formülüyle bulun. Bunu $(p, q) = (1, 0)$, $(1, 1)$ ve $(3, 0)$ için hesaplayın. İkincisi hangi modüldür?

## Ölçüler ve kompakt operatörler

13. Bir $A \subset (0, \infty)$ Borel kümesi için $\mu(A) = \int_A dx/x$ olsun. Her $c > 0$ için $\mu(cA) = \mu(A)$ olduğunu gösterin. $\mu([a, b])$ nedir? Böyle bir ölçünün adı nedir?
14. $f$ ve $g$, $(0, \infty)$ üzerinde kompakt destekli sürekli fonksiyonlar olsun. Şunu gösterin:
$$ \int_0^\infty \int_0^\infty f(xy) \, g(y) \, \frac{dx}{x} \, \frac{dy}{y} = \int_0^\infty f(x) \, \frac{dx}{x} \int_0^\infty g(y) \, \frac{dy}{y} , $$
ayrıca soldaki iki integralin sırasının önemli olmadığını gösterin. Hangi teoremi kullanıyorsunuz?
15. $L^2(0, 2\pi)$ üzerinde $(Kf)(s) = \frac{1}{2\pi}\int_0^{2\pi} (1 + 2\cos(s - t)) f(t) \, dt$ olsun. $K$ neden kompakt ve öz-eşleniktir? Bütün özdeğerlerini ve 0 olmayan özdeğerlerin özuzaylarının boyutlarını bulun.
16. $T$, bir Hilbert uzayı üzerinde kompakt öz-eşlenik bir operatör ve $E$, onun bir $\lambda \ne 0$ özdeğerine ait özuzayı olsun. $E$'nin boyutu neden sonludur? $S$, $ST = TS$ olan sınırlı bir operatör olsun. $S(E) \subseteq E$ olduğunu gösterin.
