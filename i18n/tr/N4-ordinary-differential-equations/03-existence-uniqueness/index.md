---
title: "Varlık ve teklik: Picard-Lindelöf teoremi"
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/index.md
source_hash: "f521f36f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y' = y^2$ denklemi zararsız görünür. Sağ tarafı bir polinomdur ve bütün düzlemde tanımlı ve pürüzsüzdür. Ama $y(0) = 1$ koşulunu sağlayan çözümü $1/(1 - t)$'dir ve $t = 1$ anında sonsuza gider. $y(0) = 2$ için çözüm $t = \tfrac12$ anında, $y(0) = 4$ için çözüm $t = \tfrac14$ anında sonsuza gider. @fig:exu-opening içindeki resim üçünü gösterir. Pürüzsüz bir denklemin çözümleri yalnızca sonlu bir süre yaşayabilir ve bu süre başlangıç değerine bağlıdır.

::: figure fig:exu-opening {fig=n4-exu-opening width=0.75}
$c = 1, 2, 4$ için $y' = y^2$ denkleminin $y(0) = c$ koşulunu sağlayan $y = c/(1 - ct)$ çözümleri ve düşey asimptotları $t = 1$, $\tfrac12$ ve $\tfrac14$ (kesikli). Her çözüm $(-\infty, 1/c)$ aralığında vardır ve $t \to 1/c$ iken sonsuza gider. Solda üçü de $0$'a yaklaşır.
:::

N1 ve N3, sağ taraf bir Lipschitz koşulunu sağladığında bir başlangıç değer probleminin kısa bir aralıkta tek bir çözümü olduğunu ispatladı. Bu bölüm çözümün ne kadar yaşadığını sorar. Yerel çözümleri tek bir maksimal çözümde birleştirir ve maksimal bir çözümün yalnızca her kompakt kümeyi terk ederek sona erdiğini ispatlar: çözüm sonsuza ya da tanım kümesinin kenarına gider. Lipschitz koşulu olmadığında ne olduğunu gösterir: çözüm yine vardır ama tek olmayabilir. Teklik için Osgood'un daha keskin koşulunu da ispatlar.

Zamana bağlı olmayan bir sistemde maksimal çözümler bir akış tanımlar: her noktayı kendi çözümü boyunca hareket ettiren bir dönüşümler ailesi. Akış, yörüngeleri ve değişmez kümeleri bu cildin kararlılık ve düzlem konulu Kesim III ve IV'ün dilidir. Bölüm, yörüngeler için iki araçla biter: yörüngeleri koruyan bir hız değişimi ve yörüngeler üzerinde sabit olan bir fonksiyon olan ilk integral.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- açık bir küme üzerinde bir $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ sistemini integral denklemi olarak yazmak ve sağ tarafının yerel Lipschitz olduğunu kontrol etmek;
- sistemler için Picard-Lindelöf teoremini ifade etmek ve ispatlamak, ayrıca bir anda aynı değeri alan iki çözümün, ikisinin de var olduğu her yerde aynı olduğunu ispatlamak;
- her başlangıç değer probleminin açık bir aralıkta tek bir maksimal çözümü olduğunu ispatlamak;
- maksimal bir çözümün her kompakt kümeyi terk ettiğini ispatlamak ve bunu patlamayı ya da global varlığı göstermek için kullanmak;
- Lipschitz olmayan bir denklemin çok sayıdaki çözümünü bulmak ve Osgood koşulu altında tekliği ispatlamak;
- otonom bir sistemin akışını tanımlamak, $\varphi_t \circ \varphi_s = \varphi_{t + s}$ eşitliğini ispatlamak ve zaman-$t$ dönüşümünü bir programla hesaplamak;
- bir sistemin yörüngelerini değiştirmeden zamanını değiştirmek ve yörüngeleri bir ilk integralin düzey kümeleri olarak bulmak.

## Ön koşullar

N1, Bölüm 17'den bir başlangıç değer probleminin integral biçimini, Lipschitz koşulunu, Picard-Lindelöf teoremini ve Grönwall eşitsizliğini bilmeniz gerekir (@lem:ode-integral-equation, @def:lipschitz, @thm:picard-lindelof, @thm:gronwall). N2'den zincir kuralını, dışbükey bir küme üzerinde ortalama değer eşitsizliğini ve akış çizgilerini bilmeniz gerekir (@thm:chain-rule-rn, @cor:chain-convex-lipschitz, @def:flow-line). N3'ten kompakt kümeleri ve bunlar üzerindeki sürekli dönüşümleri (@thm:cpt-heine-borel, @thm:mcont-extreme-value, @cor:mcont-nearest-point), büzülme dönüşümleriyle Picard-Lindelöf teoremini (@thm:cmap-picard-lindelof, @thm:cmap-picard-local) ve Peano teoremini (@thm:asc-peano) bilmeniz gerekir. Bölüm 1 otonom denklemleri, çitleri ve $y' = y^2 - t$ süregelen örneğini verdi. Bölüm 2 doğrusal bir sistemin $e^{tA}$ akışını verdi.
