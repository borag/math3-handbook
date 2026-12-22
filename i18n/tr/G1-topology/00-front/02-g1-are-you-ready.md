---
title: Hazır mısınız?
source: content/G1-topology/00-front/02-g1-are-you-ready.md
source_hash: "60b877a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N3 Gerçek Analiz ve F3 Kümeler Teorisi kitaplarından kullandığı becerileri kontrol eder. 15 sorusu vardır. Soruları kalemle, bilgisayarsız çözün. Çoğu kişinin yaklaşık 50 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:g1-answers içindedir ve her cevap, o beceriyi öğreten N3 ya da F3 kısmının adını verir. Sorularda $\mathbb{R}$ ve $\mathbb{R}^2$ olağan metrikleriyle alınır.

12 ya da daha fazla doğru cevabınız varsa Bölüm 1'den başlayın. Bir soruyu yanlış yaptıysanız, cevabının adını verdiği kısmı, bu kitapta o soruya ihtiyaç duyan bölüme gelmeden önce okuyun. 1'den 6'ya kadar olan sorular Bölüm 1'den itibaren gerekir. 7'den 10'a kadar olan sorular Bölüm 4 ve 5 için, soru 11 ve 12 Bölüm 11 için gerekir. 13'ten 15'e kadar olan sorular Bölüm 5, 6, 8 ve 9 için gerekir.

## Açık ve kapalı kümeler

1. $[0, 1)$, $(0, 1)$, $\mathbb{Z}$, $\mathbb{Q}$ ve $\{1/n : n \ge 1\} \cup \{0\}$ kümelerinden hangileri $\mathbb{R}$ içinde açıktır, hangileri kapalıdır? Sonra bir metrik uzayda açık kümelerin birleşiminin açık olduğunu ve iki açık kümenin kesişiminin açık olduğunu ispatlayın.
2. $\mathbb{R}^2$ içinde $A = \{(x, y) : x^2 + y^2 < 1\} \cup \{(2, 0)\}$ olsun. $A$'nın kapanışını, içini ve sınırını bulun. $A$'nın hangi noktası yalıtılmış noktadır?
3. Bir metrik uzayın bir $F$ alt kümesinin, ancak ve ancak $F$'nin noktalarından oluşan her yakınsak dizinin limiti $F$ içinde ise kapalı olduğunu ispatlayın.
4. $\mathbb{R}$'nin $[0, 2]$ alt uzayında $[0, 1)$ kümesi açık mıdır? $\mathbb{R}$ içinde açık mıdır? Bir $X$ metrik uzayının bir $Y$ alt uzayının açık kümelerinin $X$'in açık kümelerinden nasıl elde edildiğini söyleyin.

## Süreklilik

5. Metrik uzaylar arasındaki bir $f \colon X \to Y$ dönüşümünün, ancak ve ancak $Y$'nin her açık $V$ kümesi için $f^{-1}(V)$ kümesi $X$ içinde açık ise sürekli olduğunu ispatlayın. Sonra $g(t) = (\cos t, \sin t)$ ile verilen $g \colon [0, 2\pi) \to \mathbb{R}^2$ dönüşümünü alın. $g$'nin birim çember üzerine sürekli bir birebir örten dönüşüm olduğunu ve tersinin $(1, 0)$ noktasında sürekli olmadığını gösterin.
6. $\mathbb{R}^2$ üzerinde $d_1(p, q) = |p_1 - q_1| + |p_2 - q_2|$ ve $d_\infty(p, q) = \max(|p_1 - q_1|, |p_2 - q_2|)$ olsun. $d_\infty \le d_1 \le 2 d_\infty$ olduğunu ispatlayın ve buradan iki metriğin açık kümelerinin aynı olduğu sonucunu çıkarın.

## Kompaktlık ve bağlantılılık

7. $[0, 1] \cap \mathbb{Q}$, $\mathbb{R}^2$'nin birim çemberi, $\{1/n : n \ge 1\} \cup \{0\}$ ve $[0, \infty)$ kümelerinden hangileri kompakttır? $(0, 1]$ için sonlu alt örtüsü olmayan bir açık örtü verin.
8. Kompakt bir $K$ metrik uzayı üzerinde sürekli bir $f \colon K \to \mathbb{R}$ dönüşümünün bir en büyük değer aldığını ispatlayın.
9. $\mathbb{R} \setminus \{0\}$ kümesinin bağlantılı olmadığını ispatlayın. $[0, 1]$'in bağlantılı olduğu olgusunu kullanarak, sürekli bir $f \colon [0, 1] \to \mathbb{R}$ dönüşümü için ara değer teoremini ispatlayın.
10. $S = \{(x, \sin(1/x)) : 0 < x \le 1\}$ ve $T = S \cup (\{0\} \times [-1, 1])$ olsun. $T$ bağlantılı mıdır? $T$ yol bağlantılı mıdır? N3'ün sonuçlarına başvurabilirsiniz.

## Tamlık ve Baire teoremi

11. $(0, 1)$, $[0, 1]$, $\mathbb{Q}$ ve $\mathbb{Z}$'den hangileri tamdır? $(0, 1)$'den $\mathbb{R}$ üzerine bir homeomorfizma bulun. Bu, tamlık hakkında neyi gösterir?
12. Tam metrik uzaylar için Baire kategori teoremini ifade edin. Bunu kullanarak, olağan metriğiyle $\mathbb{Q}$'nun tam olmadığını ispatlayın. ($\mathbb{Q}$'yu, içi boş olan sayılabilir sayıda kapalı kümenin birleşimi olarak yazın.)

## Ordinaller, kardinaller ve seçim

13. $5$, $\omega$, $\omega + 3$, $\omega \cdot 2$ ve $\omega_1$ ordinallerinden hangileri ardıl ordinal, hangileri limit ordinaldir? $\alpha_0, \alpha_1, \alpha_2, \dots$ sayılabilir ordinaller olsun. Bunların supremumunun $\omega_1$'den küçük olduğunu ispatlayın ve ispatın seçim aksiyomunu nerede kullandığını söyleyin.
14. Bir $X$ kümesinin alt kümelerinden oluşan bir $\mathcal{A}$ ailesinin, $\mathcal{A}$'nın sonlu sayıda üyesinin her kesişimi boş olmadığında sonlu kesişim özelliği vardır. Zorn lemmasını ifade edin. Bunu kullanarak, sonlu kesişim özelliği olan her ailenin, sonlu kesişim özelliği olan maksimal bir aile tarafından içerildiğini ispatlayın.
15. $\mathfrak{c} = 2^{\aleph_0}$ olsun. $\mathbb{R}$'nin, $\mathbb{R}^2$'nin, $\mathbb{R}$'nin bütün alt kümelerinin kümesinin ve $\mathbb{R}$'den $\mathbb{R}$'ye sürekli dönüşümlerin kümesinin kardinalini bulun. Bunlardan hangisi $\mathfrak{c}$'den büyüktür?
