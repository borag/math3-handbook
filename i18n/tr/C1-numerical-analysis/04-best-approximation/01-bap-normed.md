---
title: Normlu uzayda en iyi yaklaşım
source: content/C1-numerical-analysis/04-best-approximation/01-bap-normed.md
source_hash: "c53a3e50"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[-1, 1]$ aralığında $e^{x}$ fonksiyonuna en yakın doğru hangisidir? İki fonksiyon arasındaki uzaklığı nasıl ölçeceğimizi söylemeden bu sorunun cevabı yoktur. @fig:bap-norms içindeki resim, her biri farklı bir norm için en iyi olan üç doğrunun hatalarını gösterir.

::: figure fig:bap-norms {fig=c1-bap-norms width=0.9}
$[-1, 1]$ aralığında üç $p$ doğrusunun $e^{x} - p(x)$ hataları. Birincisi maksimum normunda en iyi doğrudur: $1.2643 + 1.1752 x$ (vurgulu, $\infty$ etiketli). Diğer ikisi, 2-normunda en iyi doğru $\sinh 1 + (3/e) x$ (2 etiketli) ve 1-normunda en iyi doğru $1.1276 + 1.0422 x$ (kesikli, 1 etiketli). En büyük hatalar $0.2788$, $0.4394$ ve $0.5485$'tir. Noktalar, birinci hatanın $\pm 0.2788$ değerine ulaştığı üç noktayı gösterir.
:::

Maksimum normundaki doğrunun en büyük hatası en küçüktür. En küçük kareler doğrusunun hatasının karesinin integrali en küçüktür. Üçüncü doğrunun $\lvert e^{x} - p \rvert$ integrali en küçüktür: $0.2660$, en küçük kareler doğrusunda ise $0.2766$. Her doğru kendi normunda kazanır, diğerlerinde kaybeder.

## C[a, b] üzerinde üç norm

Sürekli gerçek fonksiyonların $C[a, b]$ uzayında üç norm kullanırız:
$$ \lVert f \rVert_1 = \int_a^b \lvert f(x) \rvert \, dx , \qquad \lVert f \rVert_2 = \Bigl( \int_a^b f(x)^2 \, dx \Bigr)^{1/2} , \qquad \lVert f \rVert_\infty = \max_{a \le x \le b} \lvert f(x) \rvert . $$ {#eq:bap-norms}
Her biri bir [[norm]]un (@def:rn-norm) aksiyomlarını sağlar. 2-normu için üçgen eşitsizliği, $\langle f, g \rangle = \int_a^b f g \, dx$ iç çarpımının Cauchy-Schwarz eşitsizliğidir. Maksimum normu, N1'deki [[uniform-norm|düzgün norm]]dur. Cauchy-Schwarz eşitsizliği ve $\lvert f \rvert \le \lVert f \rVert_\infty$ sınırı şunu verir:
$$ \lVert f \rVert_1 \le \sqrt{b - a} \, \lVert f \rVert_2 \le (b - a) \lVert f \rVert_\infty . $$
Ters yönde bir eşitsizlik yoktur. Bir karşı örnek: $\varepsilon$ uzunluğundaki bir aralıkta yüksekliği 1 olan çadır fonksiyonunda $\lVert f \rVert_\infty = 1$ ve $\lVert f \rVert_1 = \varepsilon/2$ olur. Yani sonsuz boyutlu $C[a, b]$ uzayında üç norm denk değildir. Oysa $\mathbb{R}^{m}$ üzerinde @thm:norms-equivalent gereğince bütün normlar denktir. 2-normunda küçük bir hata, bazı noktalarda büyük bir hataya izin verir.

## En iyi yaklaşım

::: definition def:bap-best (En iyi yaklaşım)
$V$ bir normlu uzay, $W$ onun bir doğrusal alt uzayı ve $f \in V$ olsun. $f$'den $W$'ye uzaklık $\operatorname{dist}(f, W) = \inf_{w \in W} \lVert f - w \rVert$ ile verilir. $\lVert f - w^* \rVert = \operatorname{dist}(f, W)$ olan bir $w^* \in W$ elemanına, $f$'ye $W$'den bir **alt uzaydan en iyi yaklaşım** (best approximation from a subspace) denir. Maksimum normlu $V = C[a, b]$ ve $W = \mathcal{P}_n$ için şunu yazarız:
$$ E_n(f) = \min_{p \in \mathcal{P}_n} \lVert f - p \rVert_\infty . $$
:::

::: lean def:bap-best
:::

$\mathcal{P}_n \subseteq \mathcal{P}_{n + 1}$ olduğundan $E_n(f)$ sayıları $n$ büyüdükçe azalır. Weierstrass yaklaşım teoremine (@thm:weierstrass-approximation) göre her sürekli $f$ için bu sayılar $0$'a yakınsar. Teorem hız hakkında bir şey söylemez. @sec:bap-series bu hızı $f$'nin pürüzsüzlüğüne bağlar. $E_n(f)$ tanımındaki minimumun gerçekten alındığını bir sonraki teorem söyler.

::: theorem thm:bap-existence (En iyi yaklaşımın varlığı)
$W$, bir $V$ normlu uzayının sonlu boyutlu bir alt uzayı olsun. O zaman her $f \in V$ için $W$'den bir en iyi yaklaşım vardır.
:::

::: proof
$\varphi_1, \dots, \varphi_m$, $W$'nin bir tabanı olsun ve $c \in \mathbb{R}^{m}$ için $\nu(c) = \lVert c_1 \varphi_1 + \dots + c_m \varphi_m \rVert$ yazalım. $\varphi_i$ bağımsız olduğundan $\nu$, $\mathbb{R}^{m}$ üzerinde bir normdur ve Öklid normuna denktir (@thm:norms-equivalent). $g(c) = \lVert f - \sum c_i \varphi_i \rVert$ fonksiyonu $\lvert g(c) - g(d) \rvert \le \nu(c - d)$ eşitsizliğini sağlar, bu yüzden süreklidir. $K = \{ c : \nu(c) \le 2 \lVert f \rVert \}$ kümesi kapalıdır ve normların denkliği nedeniyle sınırlıdır, dolayısıyla kompakttır (@thm:heine-borel). Böylece $g$, $K$ üzerinde bir $c^*$ noktasında en küçük değerini alır. $c \notin K$ için şu eşitsizlik geçerlidir:
$$ g(c) \ge \nu(c) - \lVert f \rVert > \lVert f \rVert = g(0) \ge g(c^*) , $$
çünkü $0 \in K$. Demek ki $c^*$, bütün $\mathbb{R}^{m}$ üzerinde en küçük değeri verir.
:::

::: lean thm:bap-existence
:::

İspat sonlu boyutu tek bir yerde kullanır: kapalı ve sınırlı kümeler kompakttır. Bu olmadan teorem geçersiz olur. Bazı $f$ için en yakın noktası bulunmayan, kapalı ve sonsuz boyutlu alt uzaylar vardır.

## Teklik

Bir iç çarpım uzayında cevap tektir ve ortogonal izdüşümdür.

::: proposition prop:bap-unique-2-norm (2-normunda teklik)
$V$ bir iç çarpım uzayı ve $W$ sonlu boyutlu bir alt uzay olsun. O zaman her $f \in V$ için $W$'den tek bir $w^*$ en iyi yaklaşımı vardır. Bu, $f$'nin $W$ üzerindeki [[orthogonal-projection|ortogonal izdüşümü]]dür, yani her $w \in W$ için $\langle f - w^*, w \rangle = 0$ olur.
:::

::: proof
$w_1$ ve $w_2$ en iyi yaklaşımlar olsun ve $\lVert f - w_1 \rVert = \lVert f - w_2 \rVert = d$ olsun. $u = f - w_1$ ve $v = f - w_2$ için paralelkenar yasası şunu verir:
$$ \Bigl\lVert f - \frac{w_1 + w_2}{2} \Bigr\rVert^2 = \frac{2 \lVert u \rVert^2 + 2 \lVert v \rVert^2 - \lVert u - v \rVert^2}{4} = d^2 - \frac{\lVert w_1 - w_2 \rVert^2}{4} . $$
$(w_1 + w_2)/2 \in W$ olduğundan sol taraf en az $d^2$'dir, dolayısıyla $w_1 = w_2$ olur. Gram-Schmidt ile $W$'nin ortonormal bir tabanı vardır, bu yüzden izdüşüm vardır ve @thm:best-approximation gereğince $f$'ye $W$'nin her başka noktasından daha yakındır.
:::

::: lean prop:bap-unique-2-norm
:::

@fig:bap-norms içindeki doğru için, $[-1, 1]$ üzerinde $\langle e^{x} - a - bx, 1 \rangle = 0$ ve $\langle e^{x} - a - bx, x \rangle = 0$ koşulları $2a = e - e^{-1}$ ve $\frac{2}{3} b = 2 e^{-1}$ verir. Buradan $a = \sinh 1 = 1.1752$ ve $b = 3/e = 1.1036$ bulunur.

1-normunda ve maksimum normunda teklik bozulabilir. $[-1, 1]$ üzerinde $f = 1$ ve $W = \operatorname{span}\{x\}$ alın. $\lvert c \rvert \le 1$ için $1 - cx$ fonksiyonu negatif değildir, dolayısıyla şu eşitlik sağlanır:
$$ \lVert 1 - cx \rVert_1 = \int_{-1}^{1} (1 - cx) \, dx = 2 , $$
$\lvert c \rvert > 1$ için ise $\lvert 1 - cx \rvert$ fonksiyonunun integrali $1 - cx$ fonksiyonununkinden büyüktür, yani 2'den büyüktür. $\lvert c \rvert \le 1$ olan her $cx$ bir en iyi yaklaşımdır. Bir alıştırma, aynı $W$ ile maksimum normu için benzer bir örnek verir.

Bozulmanın nedeni $x$'in aralığın içinde sıfır olmasıdır. $m$ boyutlu bir $W \subseteq C[a, b]$ alt uzayında sıfırdan farklı her $w \in W$ fonksiyonunun $[a, b]$ içinde en çok $m - 1$ sıfırı varsa, $W$ Haar koşulunu sağlar. $\mathcal{P}_n$ uzayı bu koşulu $m = n + 1$ ile sağlar. $[-1, 1]$ üzerinde $\operatorname{span}\{x\}$ sağlamaz. A. Haar 1918'de şunu ispatladı: $W$'den maksimum normunda en iyi yaklaşım her $f$ için tektir ancak ve ancak $W$ Haar koşulunu sağlıyorsa [@haar1918]. $\mathcal{P}_n$ için @sec:bap-minimax tekliği doğrudan ispatlar.

::: pitfall pit:bap-not-projection
Maksimum normunda en iyi yaklaşım bir izdüşüm değildir ve $f$'ye göre doğrusal değildir: $f + g$ için en iyi doğru, $f$ ve $g$ için en iyi doğruların toplamı değildir. Çözülecek normal denklemler yoktur. Onun yerine @sec:bap-minimax bir yineleme verir.
:::

::: check chk:bap-normed
1. $[-1, 1]$ üzerinde $\lVert x \rVert_1$, $\lVert x \rVert_2$ ve $\lVert x \rVert_\infty$ değerlerini hesaplayın ve yukarıdaki eşitsizlik zincirini kontrol edin.
2. $W$ sonlu boyutlu değilse @thm:bap-existence ispatı neden çöker?
3. $[-1, 1]$ üzerinde 2-normunda $x^2$ için $\operatorname{span}\{1\}$ alt uzayından en iyi yaklaşımı bulun.
:::
