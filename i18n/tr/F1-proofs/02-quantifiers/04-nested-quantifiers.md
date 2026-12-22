---
title: İç içe niceleyiciler ve sıraları
source: content/F1-proofs/02-quantifiers/04-nested-quantifiers.md
source_hash: "bc030b9f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki kartlarda ve kapılarda art arda iki niceleyici vardı. $P(c, d)$, “$c$ kartı $d$ kapısını açar” yüklemi olsun. Yönetici $\forall d \, \exists c \, P(c, d)$ dedi: her kapı için onu açan bir kart vardır. Temizlikçi $\exists c \, \forall d \, P(c, d)$ dedi: her kapıyı açan bir kart vardır. Bu kısımda böyle önermeleri okumayı, doğruluklarına karar vermeyi ve sıranın neden önemli olduğunu görmeyi öğreneceksiniz.

## Soldan okumak

İç içe niceleyicili bir önermeyi soldan sağa, her seferinde bir niceleyici olacak şekilde okuyun. Her niceleyici, sağındaki yüklem hakkında bir önerme kurar. Bu yüklemde, daha sağdaki niceleyicilerin harfleri hâlâ durur.

::: example ex:quant-order-integers (Tam sayılarda iki sıra)
$P(x, y)$, tam sayı ikililerinde “$x < y$” olsun.

1. $\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; x < y$. Her $x$ tam sayısı için $\exists y, \; x < y$ önermesi, $y = x + 1$ tanığıyla doğrudur. Bu yüzden önermenin tamamı doğrudur: her tam sayıdan daha büyük bir tam sayı vardır.
2. $\exists y \in \mathbb{Z}, \; \forall x \in \mathbb{Z}, \; x < y$. Bu, bir $y$ tam sayısının her tam sayıdan büyük olduğunu söyler. Yanlıştır. Her $y$ için $\forall x, \; x < y$ önermesi, $x = y$ karşı örneğiyle bozulur.
:::

İki önermede de niceleyiciler ve yüklem aynıdır. Yalnızca sıra farklıdır ve biri doğru, öbürü yanlıştır. Madde 1'de $y = x + 1$ tanığı $x$'e bağlıdır: her $x$'in kendi $y$'si vardır. Madde 2'de tek bir $y$'nin bütün $x$'lere aynı anda yetmesi gerekir. Yönetici ile temizlikçi arasındaki fark budur.

## Izgarada bir resim

Küçük bir tanım kümesinde farkı görebilirsiniz. İki harf de 1'den 5'e kadar olan sayıları dolaşsın. $P(x, y)$ doğru olduğunda bir ızgaranın $(x, y)$ noktasına bir nokta koyun. O zaman $\forall x \, \exists y \, P(x, y)$, her sütunda en az bir nokta olduğunu söyler. $\exists y \, \forall x \, P(x, y)$ önermesi ise bir satırın noktalarla dolu olduğunu söyler. @fig:quant-quantifier-grid içindeki resim iki deseni gösterir.

::: figure fig:quant-quantifier-grid {fig=f1-quantifier-grid width=0.9}
1'den 5'e kadar sayı ikililerinde iki yüklem; yüklemin doğru olduğu yerde bir nokta var. (a) $x + y = 6$ için her sütunda bir nokta vardır, bu yüzden $\forall x \, \exists y$ geçerlidir; ama hiçbir satır dolu değildir, bu yüzden $\exists y \, \forall x$ bozulur. (b) $x \le y$ için üst satır doludur, bu yüzden $\exists y \, \forall x$, $y = 5$ tanığıyla geçerlidir; her sütunda da bir nokta vardır.
:::

Dolu bir satır, her sütunda bir nokta verir. Yani “dolu olan bir satır vardır” önermesi “her sütunda bir nokta vardır” önermesini gerektirir. Bu, yalnızca ızgarada değil, her yüklem için geçerlidir.

::: proposition prop:exists-forall-implies-forall-exists ($\exists\forall$, $\forall\exists$ önermesini gerektirir)
$P(x, y)$ iki harfli bir yüklem olsun. $\exists y \, \forall x \, P(x, y)$ doğruysa $\forall x \, \exists y \, P(x, y)$ doğrudur.
:::

::: proof
$\exists y \, \forall x \, P(x, y)$ önermesinin doğru olduğunu varsayalım. O zaman her $x$ için $P(x, b)$ doğru olacak şekilde bir $b$ nesnesi vardır. Şimdi $a$, $x$'in tanım kümesinden keyfî bir nesne olsun. O zaman $P(a, b)$ doğrudur, dolayısıyla $b$, $\exists y \, P(a, y)$ için bir tanıktır. $a$ keyfî olduğundan $\forall x \, \exists y \, P(x, y)$ doğrudur.
:::

::: lean prop:exists-forall-implies-forall-exists
:::

Karşıtı yanlıştır. @fig:quant-quantifier-grid içindeki resimdeki $x + y = 6$ yüklemi bir karşı örnektir; @ex:quant-order-integers örneğindeki $\mathbb{Z}$ üzerinde $x < y$ yüklemi de öyledir. Bir otelde her kapı için bir kart olabilir ve hiçbir ana kart olmayabilir.

::: remark rem:quant-same-kind (Aynı türden iki niceleyici)
Aynı türden iki niceleyici yer değiştirebilir. $\forall x \, \forall y \, P(x, y)$ ve $\forall y \, \forall x \, P(x, y)$ önermelerinin ikisi de $P(a, b)$'nin bütün ikililer için doğru olduğunu söyler, bu yüzden aynı doğruluk değerine sahiptirler. Aynı biçimde $\exists x \, \exists y \, P(x, y)$ ve $\exists y \, \exists x \, P(x, y)$ önermelerinin ikisi de $P(a, b)$'nin en az bir ikili için doğru olduğunu söyler. Yan yana duran bir $\forall$ ile bir $\exists$ ise sırasını korumalıdır. $\forall x \, \forall y$ yerine $\forall x, y$, $\exists x \, \exists y$ yerine $\exists x, y$ yazarız.
:::

## Oyun olarak önermeler

İç içe bir önermenin doğruluğuna karar vermenin, üç ya da daha fazla niceleyicide iyi işleyen bir yolu vardır. Önermeyi iki oyunculu bir oyun olarak düşünün. İspatçı önermenin doğru olduğunu göstermek ister, Şüpheci ise yanlış olduğunu göstermek ister. Niceleyicileri soldan sağa okurlar. Her $\exists$ yerinde İspatçı harfin bir değerini seçer. Her $\forall$ yerinde Şüpheci bir değer seçer. Her oyuncu önceki seçimleri görür. Sonunda yüklem bir önerme olur ve doğruysa İspatçı kazanır. Önerme, ancak ve ancak İspatçı'nın Şüpheci'nin her oyununa karşı kazanma yolu varsa doğrudur.

::: example ex:quant-game-integers (Tam sayılarda bir oyun)
$\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; x + y = 0$ önermesini alın. Şüpheci önce oynar ve $x$'i seçer, diyelim ki $x = 17$. İspatçı da $y = -17$ seçer ve $17 + (-17) = 0$ doğrudur. İspatçı'nın her zaman kazandıran bir kuralı vardır: $y = -x$ ile karşılık vermek. Bu yüzden önerme doğrudur.

Şimdi sırayı değiştirin: $\exists y \in \mathbb{Z}, \; \forall x \in \mathbb{Z}, \; x + y = 0$. İspatçı önce oynar ve $y$'yi seçer, diyelim ki $y = 5$. Şüpheci bunu görür ve $x = 0$ seçer; $0 + 5 = 0$ yanlıştır. Her $y$ için Şüpheci'nin $x = 1 - y$ karşılığı vardır ve bu, $x + y = 1$ verir. Bu yüzden önerme yanlıştır.
:::

Hamlelerin sırası niceleyicilerin sırasıdır. Sonra oynayan oyuncu daha çok şey görür, dolayısıyla avantajlıdır. $\forall x \, \exists y$ önermesinde İspatçı, $y$'yi seçmeden önce $x$'i görür. $\exists y \, \forall x$ önermesinde ise İspatçı $y$'yi körlemesine seçmek zorundadır. @prop:exists-forall-implies-forall-exists önermesinin nedeni budur. @fig:quant-quantifier-game içindeki resim iki oyunu gösterir.

::: figure fig:quant-quantifier-game {fig=f1-quantifier-game width=1}
$\mathbb{Z}$ üzerinde $\forall x \, \exists y, \; x + y = 0$ ve $\exists y \, \forall x, \; x + y = 0$ önermeleri oyun olarak. Şüpheci $\forall$ yerinde, İspatçı $\exists$ yerinde seçer. (a) İspatçı $x$'i görür, $-x$ ile karşılık verir ve kazanır. (b) İspatçı önce $y$'yi seçmek zorundadır ve Şüpheci, toplamı 1 yapan bir $x$ ile karşılık verir.
:::

Oyun, değillemeyi de verir. Bir önermenin değillemesi, oyuncuların rollerinin değiştirildiği aynı oyundur. Bu, @sec:negating-quantifiers kısmındaki yer değiştirme kuralıdır: her $\forall$ bir $\exists$ olur, her $\exists$ da bir $\forall$ olur.

## Limitlere bir bakış

İşte bu kitaptaki üç niceleyicili en önemli önerme. $n = 1, 2, 3, \dots$ için $a_n = \tfrac1n$ sayılarına bakın, yani $1, \tfrac12, \tfrac13, \tfrac14, \dots$ sayılarına. Bunlar 0'a gittikçe yaklaşır. Bunu kesin söylemek için şöyle deriz: izin verilen her $\varepsilon > 0$ hatası için, bir $N$ indisinden itibaren her $a_n$, 0'a $\varepsilon$'dan daha yakındır:
$$ \forall \varepsilon > 0, \; \exists N \in \mathbb{N}, \; \forall n \ge N, \; |a_n - 0| < \varepsilon . $$
Bu, N1'in eksiksiz olarak vereceği “$a_n$, 0'a yakınsar” tanımıdır. Oyun olarak üç hamlesi vardır. Şüpheci, istediği kadar küçük bir $\varepsilon > 0$ hatası seçer. İspatçı bir $N$ indisi seçer. Sonra Şüpheci $n \ge N$ koşulunu sağlayan herhangi bir $n$ seçer ve $|a_n| < \varepsilon$ ise İspatçı kazanır.

::: example ex:quant-limit-game (İspatçı $1/n$ için kazanır)
Şüpheci $\varepsilon = \tfrac{1}{100}$ seçsin. İspatçı $N = 101$ seçer. Her $n \ge 101$ için $\tfrac1n \le \tfrac{1}{101} < \tfrac{1}{100}$ elde ederiz, bu yüzden İspatçı kazanır. Keyfî bir $\varepsilon > 0$ için İspatçı, $N > \tfrac1\varepsilon$ olan bir $N$ doğal sayısı seçer. O zaman her $n \ge N$ için $n > \tfrac1\varepsilon$ olur, dolayısıyla $\tfrac1n < \varepsilon$ olur. İspatçı'nın her oyuna karşı kazanan bir kuralı vardır, bu yüzden önerme doğrudur.
:::

Oyunda $N$ indisi $\varepsilon$'a bağlıdır: daha küçük bir hata daha geç bir indis ister. @fig:quant-limit-preview içindeki resim, 0 çevresindeki $\varepsilon$ genişliğindeki bandı ve kendisinden itibaren bütün noktaların bantta kaldığı $N$ indisini gösterir.

::: figure fig:quant-limit-preview {fig=f1-limit-preview width=0.9}
$n = 1, 2, \dots, 20$ için nokta olarak $a_n = 1/n$ sayıları. Boyalı bant, 0'a $\varepsilon = 0.15$'ten yakın sayıları içerir. $N = 7$ indisinden itibaren her nokta bandın içinde kalır. Daha küçük bir $\varepsilon$ daha büyük bir $N$ ister.
:::

Şimdi yer değiştirme kuralı, $b_n$ sayılarının 0'a yakınsamamasının ne demek olduğunu söyler:
$$ \exists \varepsilon > 0, \; \forall N \in \mathbb{N}, \; \exists n \ge N, \; |b_n| \ge \varepsilon . $$
Öyle bir $\varepsilon$ hatası vardır ki, ne kadar geç başlarsanız başlayın, daha sonraki bir terim 0'dan en az $\varepsilon$ uzaktadır. $b_n = (-1)^n$ için $\varepsilon = \tfrac12$ hatası işe yarar: her terim için $|b_n| = 1 \ge \tfrac12$ olur.

::: pitfall pit:quant-order-limit (Bir tanımda sırayı değiştirmek)
Limit tanımındaki ilk iki niceleyicinin yerini değiştirirseniz $\exists N, \; \forall \varepsilon > 0, \; \forall n \ge N, \; |a_n| < \varepsilon$ önermesini elde edersiniz. Bu, tek bir $N$ indisinin bütün hatalar için aynı anda işe yaradığını söyler. Böylece her $\varepsilon > 0$ için $|a_n| < \varepsilon$ olur ve dolayısıyla her $n \ge N$ için $a_n = 0$ olur. $\tfrac1n$ sayıları bu özelliğe sahip değildir. Bir tanımda bir $\forall$ ile bir $\exists$ işaretinin sırasını asla değiştirmeyin.
:::

::: check chk:quant-nested
1. $\mathbb{N}$ üzerinde her önermenin doğruluk değerini verin. (a) $\exists x \, \forall y, \; x \le y$. (b) $\forall y \, \exists x, \; x < y$. (c) $\forall x \, \exists y, \; y = x^2$. (d) $\exists y \, \forall x, \; y = x^2$.
2. $a_n = \tfrac1n$ için limit oyununda Şüpheci $\varepsilon = 0.003$ seçiyor. İspatçı'yı kazandıran bir $N$ indisi verin.
3. $\forall x \in \mathbb{R}, \; \exists y \in \mathbb{R}, \; y^2 = x$ önermesini değilleyin. Önerme ile değillemesinden hangisi doğrudur?
:::
