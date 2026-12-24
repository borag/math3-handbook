---
title: "Rastgele bir kafes"
source: content/G12-lie-groups/12-lattices/01-mahl-opening.md
source_hash: "e314207f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

*Kafes* sözcüğünün bu bölümde iki anlamı vardır. $\mathbb{R}^n$'*de bir kafes*, $\mathbb{R}^n$'nin bir tabanının bütün tam sayı bileşimlerinin $\Lambda = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_n$ kümesidir. *Bir Lie grubunda kafes*, Kısım 12.2'nin tanımladığı bir özelliği taşıyan ayrık bir alt gruptur. $\mathbb{R}^n$'deki kafesler, $\mathbb{R}^n$ grubuyla, ikinci anlamın ilk örnekleridir.

$g$, sütunları $v_1, \dots, v_n$ olan matrisse $\Lambda = g\mathbb{Z}^n$'dir. $\{ \sum_i x_iv_i : 0 \le x_i < 1 \}$ kutusu $\Lambda$'nın bir *hücresidir* ve hacmi $|\det g|$'dir. Bu sayı tabana bağlı değildir. $\Lambda$'nın iki tabanından biri ötekinden, tersi de tam sayılı olan bir tam sayı matrisiyle elde edilir ve bu matrisin determinantı $\pm 1$'dir. $|\det g|$ sayısına $\Lambda$'nın *eş hacmi* diyoruz. Başka bir şey söylemedikçe bundan sonra eş hacim $1$'dir.

Rastgele bir konumun kolay bir durumu vardır. $\Lambda$'yı sabit tutun ve rastgele bir vektörle öteleyin.

::: example ex:mahl-shift (Rastgele bir öteleme)
$\det g = 1$ olan $\Lambda = g\mathbb{Z}^n$, $C$ onun hücresi ve $B$ hacmi $A$ olan bir Borel kümesi olsun. $C$'nin bir $x$ noktasını, düzgün dağılımla, rastgele seçin. $x + \Lambda$'nın $B$'deki noktalarının ortalama sayısı
$$ \int_C \sum_{v \in \Lambda} \mathbf{1}_B(x + v) \, dx = \sum_{v \in \Lambda} \int_{C + v} \mathbf{1}_B(y) \, dy = \int_{\mathbb{R}^n} \mathbf{1}_B(y) \, dy = A , $$ {#eq:mahl-shift}
olur, çünkü hücrenin $C + v$ ötelemeleri $\mathbb{R}^n$'yi örtüşmeden örter. $\Lambda$ üzerinden bir toplam ile bir hücre üzerinde bir integral, $\mathbb{R}^n$ üzerinde bir tek integral oldu. Bu adıma *açma* (unfolding) denir ve bölümün tamamı onu kullanır.
:::

Bizim sorumuz daha zordur. $0$ noktası yerinde kalır, rastgele olan kafesin biçimidir. Eş hacmi $1$ olan bütün kafeslerin kümesi üzerinde etki eden bir grup vardır: $h \in SL(n, \mathbb{R})$, $\Lambda$'yı $h\Lambda$'ya gönderir. Etki geçişlidir, çünkü $g\mathbb{Z}^n$, $\mathbb{Z}^n$'nin görüntüsüdür. Tabanın bir vektörünün yerine negatifi konursa determinantın işareti değişir, dolayısıyla $\det g = 1$ alabiliriz. $\mathbb{Z}^n$'nin sabitleyeni $SL(n, \mathbb{Z})$'dir. Demek ki kafeslerin kümesi $SL(n, \mathbb{R})/SL(n, \mathbb{Z})$ bölüm uzayıdır ve düzgün bir dağılım, onun üzerinde $SL(n, \mathbb{R})$ altında değişmez olan bir olasılık ölçüsü olmalıdır. Ne zaman değişmez bir ölçü olduğunu Bölüm 5 söyler. Yeni soru, toplam kütlesinin sonlu olup olmadığıdır.

Düzlemin kafesleri üzerinde böyle bir dağılım olduğunu varsayalım. $\mathbb{R}^2$ üzerindeki bir $f \ge 0$ fonksiyonu için $E(f)$, $\sum_{v \in \Lambda,\, v \ne 0} f(v)$'nin ortalaması olsun. Dağılım değişmezdir, dolayısıyla her $h \in SL(2, \mathbb{R})$ için $E(f \circ h) = E(f)$'dir. Demek ki $E(f)$, $f$'nin, $\mathbb{R}^2 \setminus \{0\}$ üzerinde $SL(2, \mathbb{R})$'nin değişmez bıraktığı bir ölçüye göre integralidir. Alan böyle bir ölçüdür ve @thm:lhaa-quotient-measure gereğince katları dışında başkası yoktur. Demek ki $E(f) = c\int f$ olmasını bekleriz. Büyük bir diskte kafes noktalarının sayısı alana yakındır ve bu, $c = 1$ olduğunu düşündürür.

Bu argümanda bir boşluk vardır: $E(f)$ sonsuz olabilir. Kısım 12.6 bu boşluğu içermeyen bir ispat verir. Ayrıca $\Lambda$'nın *ilkel vektörlerini*, yani $w \in \Lambda$ ve $m \ge 2$ ile $mw$ olmayanları sayar. Bunların alanı $A$ olan bir bölgedeki ortalama sayısı $6A/\pi^2 \approx 0.6079A$'dır.

::: check chk:mahl-opening
1. $(2, 0)$, $(1, \frac12)$'nin, eş hacmi $1$ olan bir kafesin tabanı olduğunu gösterin. Kafes $(0, 1)$'i içerir mi? Bu bir ilkel vektör müdür?
2. $B$'deki noktaların ortalama sayısı neden $B$'nin biçimi hakkında hiçbir bilgi içermez?
3. $1$ boyutta ters giden nedir?
:::
