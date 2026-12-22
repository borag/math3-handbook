---
title: Dışbükey kümeler ve ayırma
source: content/C4-optimization/01-convex-sets/index.md
source_hash: "ebc1b4a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çiftlik hayvanlarını iki yemle besliyor. Birinci yemin bir kilogramı $N_1$, $N_2$ ve $N_3$ besin maddelerinden sırasıyla 2, 1 ve 1 birim içeriyor. İkinci yemin bir kilogramı ise 1, 1 ve 3 birim içeriyor. Her hayvanın günde en az 4, 3 ve 6 birime ihtiyacı var. Birinci yemden $x$ kilogram, ikinci yemden $y$ kilogram verildiğinde, diyet şu durumda yeterlidir:
$$ 2x + y \ge 4 , \qquad x + y \ge 3 , \qquad x + 3y \ge 6 , \qquad x \ge 0 , \quad y \ge 0 . $$ {#eq:cvxs-diet}
Her eşitsizlik bir yarı düzlem tanımlar. @fig:cvxs-opening içindeki resim, beş yarı düzlemin kestiği bölgeyi gösterir. Bölgenin dört köşesi vardır ve yukarı ve sağa doğru sonu gelmeden uzanır.

::: figure fig:cvxs-opening {fig=c4-cvxs-opening width=0.8}
@eq:cvxs-diet eşitsizliklerini sağlayan diyetler: her doğrunun uygun tarafında kalan boyalı bölge; köşeleri $(0, 4)$, $(1, 2)$, $(\frac32, \frac32)$ ve $(6, 0)$. Kesikli $3x + 2y = 7$ doğrusu bölgeye yalnızca $(1, 2)$ noktasında değer; yemlerin kilogramı 3 ve 2 olduğunda en ucuz diyet budur.
:::

Yemlerin kilogram fiyatı 3 ve 2 olsun. En ucuz diyet, bölge üzerinde $3x + 2y$ ifadesini minimize eder. $c$ büyüdükçe $3x + 2y = c$ paralel doğruları düzlemi tarar. Bölgeyle ilk kesişen doğru $3x + 2y = 7$ doğrusudur ve bölgeyle yalnızca $(1, 2)$ köşesinde kesişir. Hiçbir diyet neden 7'den ucuz olamaz? İlk iki talebin toplamı $3x + 2y \ge 7$ eşitsizliğidir. Böylece her talebe bir tane düşen $(1, 1, 0)$ çarpanları, 7'nin minimum olduğunu ispatlar.

Kitabın tamamı bu resimden doğar. Bölge bir dışbükey kümedir: iki diyetle birlikte onların her karışımını da içerir. Minimum bir köşede, yani bir uç noktadadır. Optimalliğin ispatı, kısıtların negatif olmayan çarpanlarla toplamıdır ve $3x + 2y = 7$ doğrusu bölgeyi daha düşük maliyetli noktalardan ayırır. Bu bölüm, bu sözcüklerin arkasındaki geometriyi $\mathbb{R}^n$ içinde verir. Ele aldığı konular şunlardır: dışbükey kümeler, örtüler, koniler ve dual koniler, kapalı bir dışbükey kümedeki en yakın nokta, hiperdüzlemlerle ayırma, çözümü olmayan doğrusal eşitsizlikler üzerine Farkas lemması ve çokyüzlülerin uç noktaları. Bölüm 3 ve 4 çarpanları optimallik ve dualite teorisine, Bölüm 5 ise köşeleri simpleks yöntemine dönüştürür.

Programlar `examples/C4/convex/` içindedir. Her resim, sayılarını kontrol eden ve `figs/C4/` içinde bulunan bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümenin dışbükey olup olmadığına karar vermek;
- $\mathbb{R}^n$ içinde bir dışbükey örtünün noktasını, en çok $n + 1$ noktanın dışbükey bileşimi olarak yazmak (Carathéodory teoremi);
- bir koninin dual konisini bulmak ve ortantın, ikinci mertebeden koninin ve pozitif yarı tanımlı matrisler konisinin öz-dual olduğunu göstermek;
- bir kutuya, bir yuvara, bir yarı uzaya ve standart simplekse izdüşümü hesaplamak ve bir adayı geniş açı ölçütüyle test etmek;
- bir noktayı kapalı bir dışbükey kümeden ayırmak ve bir sınır noktasında destek hiperdüzlemi bulmak;
- Farkas lemmasını ispatlamak ve bir doğrusal sistemin çözümü olmadığını gösteren bir sertifika bulmak;
- bir çokyüzlünün uç noktalarını aktif kısıtlarından bulmak ve küpün, çapraz politopun ve simpleksin köşelerini ve yüzlerini saymak.

## Ön koşullar

N2'den şunlara ihtiyacınız var: [[euclidean-norm|Öklid normu]] (@def:euclidean-norm) ve diğer [[norm|normlar]] (@def:rn-norm), [[hyperplane|hiperdüzlemler]] (@def:hyperplane) ve bir hiperdüzleme uzaklık (@prop:rn-distance-hyperplane). Ayrıca [[open-set|açık]] ve [[closed-set|kapalı kümeler]], [[interior|iç]], [[closure|kapanış]] ve [[boundary|sınır]] (@def:open-set, @def:closed-set, @def:interior, @def:closure, @def:boundary) gerekir. Son olarak [[compact-set|kompakt kümeler]] (@def:compact-rn) ile Heine-Borel teoremi (@thm:heine-borel), Bolzano-Weierstrass teoremi (@thm:bolzano-weierstrass-rn) ve uç değer teoremi (@thm:extreme-value-rn) ve @sec:top-connected kısmındaki [[convex-set|dışbükey kümeler]] gerekir. N3'ten [[complete-metric-space|tam metrik uzaylar]] (@def:cmpl-complete) ve [[lipschitz-map|Lipschitz dönüşümleri]] (@def:mcont-lipschitz) gerekir. A1'den [[inner-product|iç çarpım]] (@def:inner-product), bir alt uzaya [[orthogonal-projection|ortogonal izdüşüm]] (@def:orthogonal-projection, @thm:best-approximation), [[positive-semidefinite|pozitif yarı tanımlı]] matrisler (@def:positive-semidefinite) ve spektral teorem (@thm:spectral-real) gerekir. A2'den [[linear-functional|doğrusal fonksiyoneller]] ve [[dual-space|dual uzay]] (@def:dual-functional, @def:dual-space) ile onların çekirdekleri olan, 0'dan geçen hiperdüzlemler (@prop:dual-hyperplane) gerekir.
