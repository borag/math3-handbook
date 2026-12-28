---
title: Arşimet özelliği ve rasyonel sayıların yoğunluğu
source: content/N1-calculus/01-real-numbers/04-archimedean.md
source_hash: "0782242a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tamlığın ilk sonucu, ispata ihtiyaç duymayacak kadar sade görünür: doğal sayılar $\mathbb{R}$ içinde üstten sınırlı değildir. Ama sıralı cismin aksiyomları bunu tek başına vermez. Her doğal sayıdan büyük bir elemanı olan sıralı cisimler vardır (@rem:reals-non-archimedean) ve böyle bir cisimde $1, \tfrac12, \tfrac13, \dots$ dizisi 0'a küçülmez. $\mathbb{R}$ içindeki ispat supremumu kullanır.

::: theorem thm:reals-archimedean (Arşimet özelliği)
Her $x$ gerçek sayısı için $n > x$ olan bir $n$ doğal sayısı vardır.
:::

::: proof
Bir $x$ sayısının aşılmadığını varsayalım, yani her $n \in \mathbb{N}$ için $n \le x$ olsun. O zaman $\mathbb{N}$ boş değildir ve üstten sınırlıdır, tamlıktan dolayı bir $s$ supremumu vardır. $s - 1$ sayısı $s$'den küçüktür, bu yüzden $\mathbb{N}$'nin bir üst sınırı değildir ve bir $n \in \mathbb{N}$ için $n > s - 1$ olur. O zaman $n + 1 > s$ ve $n + 1$ bir doğal sayıdır. Bu, $s$'nin $\mathbb{N}$'nin bir üst sınırı olarak seçilmesiyle çelişir.
:::

::: lean thm:reals-archimedean
:::

Buna $\mathbb{R}$'nin **Arşimet özelliği** (Archimedean property) denir. Olağan biçimi iki uzunluğu karşılaştırır. $a > 0$ ve $b$ gerçek sayı olsun. Teoremi $x = b / a$ için uygularsak $n > b/a$ olan bir $n$ buluruz, yani $na > b$ olur. $a$ adımı ne kadar kısa ve $b$ ne kadar uzak olursa olsun, $a$ uzunluğunda yeterince çok adım $b$'yi aşar. Arşimet bu kuralı uzunluklar ve alanlar için kullandı ve @fig:reals-archimedes onu çizer.

::: figure fig:reals-archimedes {fig=n1-archimedes width=1}
Arşimet özelliği. 0'dan başlayarak uç uca konan $a = 0.7$ uzunluğundaki adımlar $b = 4.5$ noktasını aşar: altı adımdan sonra $4.2 < b$ değerine ulaşırlar, yedinci adım $4.9 > b$ değerine ulaşır.
:::

Analizin en çok kullandığı biçim, $a = \varepsilon$ ve $b = 1$ için olandır.

::: corollary cor:reals-one-over-n (Küçük ters sayılar)
Her $\varepsilon > 0$ için $1/n < \varepsilon$ olan bir $n \ge 1$ doğal sayısı vardır. O zaman her $m \ge n$ için de $1/m < \varepsilon$ olur.
:::

::: proof
@thm:reals-archimedean, $n > 1/\varepsilon$ olan bir $n$ verir ve $1/\varepsilon > 0$ olduğu için $n \ge 1$ olur. @prop:reals-order-rules içindeki madde 5 $n > 1/\varepsilon$ eşitsizliğini $1/n < \varepsilon$ eşitsizliğine çevirir. $m \ge n$ için $1/m \le 1/n < \varepsilon$ olur.
:::

::: lean cor:reals-one-over-n
:::

$\varepsilon = 0.003$ için $n > 1/0.003 = 333.3$ gerekir, bu yüzden $n = 334$ işe yarar, daha büyük her $n$ de işe yarar. Bu sonuç, @ex:reals-sup-examples içindeki madde 2'yi tamamlar: $\sup \{1 - 1/n\} = 1$.

## Tam kısımlar

::: definition def:reals-integer-part (Tam kısım)
Bir $x$ gerçek sayısı için $k \le x$ olan en büyük $k$ tam sayısına $x$'in **tam kısım** (integer part) değeri denir. Bunu $\lfloor x \rfloor$ diye yazarız. Bu sayı, şu eşitsizliği sağlayan tek bir tam sayıdır:
$$ \lfloor x \rfloor \le x < \lfloor x \rfloor + 1 . $$
:::

::: lean def:reals-integer-part
:::

Yani $\lfloor 2.7 \rfloor = 2$, $\lfloor 5 \rfloor = 5$ ve $\lfloor -2.7 \rfloor = -3$. Sayı doğrusunda $\lfloor x \rfloor$, $x$'i içeren birim aralığın sol ucundaki tam sayıdır.

Tanım, böyle bir en büyük tam sayının var olduğunun ispatını ister. $K = \{ k \in \mathbb{Z} : k \le x \}$ kümesi $x$ ile üstten sınırlıdır. Küme boş değildir: @thm:reals-archimedean gereğince bir $m \in \mathbb{N}$ için $m > -x$ olur ve o zaman $-m \in K$ olur. Üstten sınırlı, boş olmayan bir tam sayı kümesinin en büyük bir elemanı vardır; bu, $\mathbb{N}$'nin iyi sıralanmasından çıkar (F1, Bölüm 7). $k$, $K$'nin en büyük elemanı olsun. O zaman $k \le x$ olur ve $k + 1 \notin K$ olduğundan $x < k + 1$ olur. Bu özelliği sağlayan iki $k$ ve $k'$ tam sayısı için $\lvert k - k' \rvert < 1$ olur, bu yüzden eşittirler.

## Gerçek sayılar arasındaki rasyonel sayılar

Rasyonel sayıların boşlukları vardır ama $\mathbb{R}$ içinde her yerdedirler: uzunluğu pozitif olan her aralık, ne kadar kısa olursa olsun, bir rasyonel sayı içerir.

::: definition def:reals-dense (Yoğun küme)
$x < y$ olan her $x, y$ gerçek sayısı için $x < d < y$ olan bir $d \in D$ varsa, $\mathbb{R}$'nin $D$ alt kümesine $\mathbb{R}$ içinde **yoğun** (dense) denir.
:::

::: lean def:reals-dense
:::

::: theorem thm:reals-rationals-dense (Rasyonel sayıların yoğunluğu)
$\mathbb{Q}$ kümesi $\mathbb{R}$ içinde yoğundur: $x < y$ olan her $x, y$ gerçek sayısı için $x < q < y$ olan bir $q$ rasyonel sayısı vardır.
:::

::: proof
Fikir, $1/n$ adımlı ve $y - x$ boşluğundan daha ince bir ızgaradır. @cor:reals-one-over-n gereğince $1/n < y - x$ olan bir $n \ge 1$ vardır, yani $nx + 1 < ny$ olur. $m = \lfloor nx \rfloor + 1$ olsun. O zaman $m - 1 \le nx < m$ olur, dolayısıyla
$$ nx < m \le nx + 1 < ny . $$
$n$'ye bölelim: $x < m/n < y$. Demek ki $q = m/n$ işe yarar.
:::

::: lean thm:reals-rationals-dense
:::

@fig:reals-rational-between ispatı çizer. $m/n$ ızgara noktaları birbirinden $1/n$ uzaklıktadır, $x$'ten $y$'ye olan boşluk $1/n$'den uzundur, bu yüzden bir ızgara noktası bu boşluğu atlayamaz.

::: figure fig:reals-rational-between {fig=n1-rational-between width=1}
$x = 0.41$ ile $y = 0.58$ arasında bir rasyonel sayı. Boşluk $0.17 > 1/6$ olduğu için $1/6$ adımlı ızgaranın bu boşlukta bir noktası vardır. $x$'in sağındaki ilk ızgara noktası $m/n = 3/6 = 1/2$'dir.
:::

::: example ex:reals-rational-between (Kısa bir aralıkta bir rasyonel sayı)
$x = 0.71$ ve $y = 0.74$ olsun. Boşluk $0.03$'tür ve $1/34 \approx 0.0294 < 0.03$ olduğundan $n = 34$ işe yarar. O zaman $nx = 24.14$, $m = \lfloor 24.14 \rfloor + 1 = 25$ ve $q = 25/34 \approx 0.7353$ olur; bu sayı $0.71$ ile $0.74$ arasındadır. Daha küçük bir payda da işe yarayabilir (burada $3/4$ yaramaz ama $5/7 \approx 0.714$ yarar); ispat bir rasyonel sayı verir, en basitini değil.
:::

Teoremi $x < q$ ve $q < y$ için yeniden uygulayın. Bu, iki rasyonel sayı daha verir ve böyle devam eder, bu yüzden uzunluğu pozitif olan her aralık sonsuz sayıda rasyonel sayı içerir. @exr:reals-irrationals-dense, irrasyonel sayıların da yoğun olduğunu gösterir.

::: remark rem:reals-non-archimedean (Arşimet özelliği olmayan bir sıralı cisim)
$F$, $q \neq 0$ olmak üzere gerçek katsayılı polinomların $p(t)/q(t)$ kesirlerinin kümesi olsun. $p$ ile $q$'nun baş katsayıları aynı işaretliyse böyle bir kesre pozitif diyelim. Bu sıralamayla $F$ bir sıralı cisimdir ve her $n \in \mathbb{N}$ için $t - n$ pozitiftir, yani her $n$ için $t > n$ olur. $F$ içinde doğal sayılar $t$ ile üstten sınırlıdır ve $1/t$, her $1/n$'den küçük pozitif bir elemandır. Demek ki $F$, içinde @thm:reals-archimedean geçerli olmayan bir sıralı cisimdir ve yukarıdaki ispata göre tam değildir. @exr:reals-rational-functions ayrıntıları kontrol eder.
:::

::: check chk:archimedean
1. $1/n < 0.0007$ olan en küçük $n$'yi bulun.
2. $\lfloor -0.5 \rfloor$, $\lfloor 7 \rfloor$ ve $\lfloor 10/3 \rfloor$ değerlerini hesaplayın.
3. $x = 0.2$ ve $y = 0.25$ için @thm:reals-rationals-dense ispatını izleyin. Hangi $n$ ve $m$ değerlerini verir?
:::
