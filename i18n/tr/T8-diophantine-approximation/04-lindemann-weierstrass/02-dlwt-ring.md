---
title: Bir halka olarak üstel toplamlar
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/02-dlwt-ring.md
source_hash: "d6a23c15"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bağıntıyı eşlenikleriyle çarpmak istiyoruz. Bundan sonra yeni bağıntı hâlâ bir şey söyler mi? Sıfırdan farklı iki sayının çarpımı sıfır değildir, ama çarpanlarımızdan biri, sıfır olduğunu varsaydığımız bir sayıdır. Açılmış çarpımın bütün terimleri sadeleşebilir ve elimizde yalnızca $0 = 0$ kalabilirdi. Bunu dışlamak için toplamlara, bir değer almalarından önce bakmamız gerekir.

## Biçimsel toplamlar ve değerleri

::: definition def:dlwt-ring (Üstellerin biçimsel toplamları)
Bir $\alpha$ karmaşık sayısı için bir $[\alpha]$ sembolü alırız. *Biçimsel toplam*, farklı $\alpha_i \in \mathbb{C}$ üsleri ve $\beta_i \in \mathbb{C}$ katsayıları ile yazılan şu sonlu toplamdır:
$$ A = \beta_1[\alpha_1] + \dots + \beta_n[\alpha_n] $$
Katsayısı $0$ olan terimler eklenebilir ya da yazılmayabilir. İki biçimsel toplam, her üssün katsayısı ikisinde de aynıysa eşittir. Biçimsel toplamların $\mathcal{E}$ kümesi, katsayıların toplanması ve dağılma özelliğiyle toplamlara genişletilen $[\alpha][\alpha'] = [\alpha + \alpha']$ çarpımı ile bir halkadır. $A$'nın *değeri* şu karmaşık sayıdır:
$$ \operatorname{ev}(A) = \beta_1e^{\alpha_1} + \dots + \beta_ne^{\alpha_n} . $$
:::

$\mathcal{E}$'nin birimi $[0]$'dır ve $\beta[0]$ yerine $\beta$ yazarız. Halka aksiyomları $\mathbb{C}$'deki toplama kurallarından çıkar. Cebirde $\mathcal{E}$'ye $\mathbb{C}$ toplamsal grubunun grup halkası denir. Bir $AA'$ çarpımında $\gamma$'nın katsayısı, $\alpha_i + \alpha'_j = \gamma$ olan bütün $\beta_i\beta'_j$ çarpımlarının toplamıdır.

$e^{\alpha+\alpha'} = e^\alpha e^{\alpha'}$ eşitliğinden (@thm:cps-exp-add) şunu elde ederiz:
$$ \operatorname{ev}(A + A') = \operatorname{ev}(A) + \operatorname{ev}(A'), \qquad \operatorname{ev}(AA') = \operatorname{ev}(A)\operatorname{ev}(A') . $$ {#eq:dlwt-value}
Demek ki $\operatorname{ev} \colon \mathcal{E} \to \mathbb{C}$ bir halka homomorfizmasıdır.

Katsayılarının ve üslerinin hepsi cebirsel olan bir biçimsel toplamın değerine **cebirsel katsayılı üstel toplam** (exponential sum with algebraic coefficients) denir. Bu özelliği taşıyan biçimsel toplamlar da bir halka oluşturur, çünkü $\overline{\mathbb{Q}}$ bir cisimdir. Bu daha küçük halka üzerinde @thm:dlwt-linear, $\operatorname{ev}(A) = 0$ eşitliğinin yalnızca $A = 0$ için geçerli olduğunu söyler. Bu, sayılar üzerine bir önermedir ve analiz gerektirir. Şimdi ispatlayacağımız lemma ise biçimsel toplamlar üzerine bir önermedir ve kolaydır.

::: example ex:dlwt-product (Sadeleşme içeren bir çarpım)
$[0] + [\sqrt2] + [-\sqrt2]$ toplamını $[\sqrt2] - [0]$ ile çarpın. Altı çarpım @fig:dlwt-product içindedir. İki hücre çifti sadeleşir ve sonuç $[2\sqrt2] - [-\sqrt2]$ olur. Değerler $5.3563\ldots$, $3.1132\ldots$ ve bunların çarpımı $16.6757\ldots = e^{2\sqrt2} - e^{-\sqrt2}$ sayısıdır.
:::

::: figure fig:dlwt-product {fig=t8-dlwt-product width=0.8}
Tablo olarak iki biçimsel toplamın çarpımı. Bir satır ve bir sütun, üslerinin toplamını ve katsayılarının çarpımını verir. Aynı işareti taşıyan hücreler sadeleşir. Geriye boyalı iki hücre kalır.
:::

::: pitfall pit:dlwt-value-zero (Sıfırdan farklı bir biçimsel toplamın değeri sıfır olabilir)
$[i\pi] + [0]$ biçimsel toplamı sıfır değildir, çünkü iki üste katsayısı $1$'dir. Değeri $e^{i\pi} + 1 = 0$'dır. Demek ki $\operatorname{ev}$, $\mathcal{E}$'nin tamamı üzerinde birebir değildir. Teorem, üsler ve katsayılar cebirsel ise birebir olduğunu söyler. “Değer sıfırdır” önermesinden “biçimsel toplam sıfırdır” sonucunu çıkaramayız; bunu yapmak teoremi varsaymak olurdu.
:::

## Toplamayla uyumlu bir sıralama

Sıfırdan farklı iki polinomun çarpımı sıfır değildir, çünkü baş terimlerin çarpımının bir eşi yoktur. Aynı akıl yürütmeyi burada kullanmak için hangi üssün baş üs olduğunu söylememiz gerekir.

::: lemma lem:dlwt-order (Karmaşık sayıların bir sıralaması) {lean="none: Mathlib has the order as the lexicographic order of a product"}
Karmaşık sayılar için $z \prec w$, $\operatorname{Re}z < \operatorname{Re}w$ olması ya da $\operatorname{Re}z = \operatorname{Re}w$ ve $\operatorname{Im}z < \operatorname{Im}w$ olması demek olsun.

1. Bütün $z, w$ için $z \prec w$, $z = w$, $w \prec z$ durumlarından yalnız biri geçerlidir ve $z \prec w \prec u$ ise $z \prec u$ olur.
2. $z \prec w$ ise her $u$ için $z + u \prec w + u$ olur.
3. $z \preceq w$ ve $z' \preceq w'$ ise $z + z' \preceq w + w'$ olur; eşitlik yalnızca $z = w$ ve $z' = w'$ ise geçerlidir.
:::

Burada $z \preceq w$, $z \prec w$ ya da $z = w$ demektir.

::: proof
(1) Gerçek kısımları karşılaştırın, bunlar eşitse sanal kısımları karşılaştırın. Her iki karşılaştırma da gerçek sayıların karşılaştırmasıdır ve bu kurallar gerçek sayılarda geçerlidir. (2) $u$'yu eklemek, her iki gerçek kısma aynı gerçek sayıyı ve her iki sanal kısma aynı gerçek sayıyı ekler. Demek ki iki karşılaştırmanın her biri öncekiyle aynı sonucu verir. (3) Madde 2 gereğince $z + z' \preceq w + z' \preceq w + w'$ olur. $z \prec w$ ya da $z' \prec w'$ ise iki adımdan biri kesindir ve madde 1 gereğince toplamlar farklıdır.
:::

Bu sıralama toplamlar için yapılmıştır. Çarpımlarla uyumlu değildir: $0 \prec i$, ama $i \cdot i = -1 \prec 0$. $\mathbb{C}$ cisminin her iki işlemle uyumlu bir sıralaması yoktur ve buna ihtiyacımız da yoktur.

$A \neq 0$ için $A$'nın *baş üssü*, katsayısı sıfırdan farklı olan üslerin $\prec$ sıralamasına göre en büyüğü olsun. Bu üs vardır, çünkü $A$'nın sonlu sayıda terimi vardır.

::: lemma lem:dlwt-no-zero-divisors (Sıfır bölen yoktur) {lean="none: exercise exr:dlwt-lean proves it"}
$A, A' \in \mathcal{E}$ sıfırdan farklı olsun ve baş üsleri $\lambda$ ve $\lambda'$ olsun. O zaman $AA' \neq 0$ olur ve baş üssü $\lambda + \lambda'$ olur. Demek ki sonlu sayıda, her biri sıfırdan farklı biçimsel toplamın çarpımı sıfır değildir.
:::

::: proof
$\alpha$, $A$'nın bir üssü ve $\alpha'$, $A'$'nın bir üssü olsun; her ikisinin katsayısı da sıfırdan farklı olsun. O zaman $\alpha \preceq \lambda$ ve $\alpha' \preceq \lambda'$ olur. @lem:dlwt-order gereğince $\alpha + \alpha' \preceq \lambda + \lambda'$ olur; eşitlik yalnızca $\alpha = \lambda$ ve $\alpha' = \lambda'$ için geçerlidir. Demek ki $\lambda + \lambda'$ üssüne terimlerin tek bir çarpımı katkı verir. Bunun katsayısı, sıfırdan farklı iki karmaşık sayının çarpımıdır. $AA'$ çarpımının bütün diğer üsleri daha küçüktür. Son cümle tümevarımla elde edilir.
:::

@fig:dlwt-order lemmayı iki biçimsel toplam için gösterir. İki üs çiftinin toplamı aynı olabilir ve o zaman katsayılar sadeleşebilir. Baş üs için böyle bir tehlike yoktur.

::: figure fig:dlwt-order {fig=t8-dlwt-order width=0.9}
Solda: @ex:dlwt-leading içindeki $A$'nın (noktalar) ve $A'$'nın (kareler) üsleri; baş üsler renklidir. Sağda: her birinden bir üs alınarak elde edilen toplamlar. İçi boş noktaya iki kez ulaşılır. Renkli nokta $AA'$ içinde baştadır ve ona bir kez ulaşılır. Gerçek kısmı en büyük olan iki noktadan üstteki baştadır.
:::

::: example ex:dlwt-leading (Şekildeki toplamlar)
$A = [1+i] - [1-i] + [0]$ ve $A' = [i] + [-i]$ olsun. Baş üsler $1 + i$ ve $i$'dir. $1$ üssüne, $(1+i) + (-i)$ olarak $1$ katsayısıyla ve $(1-i) + i$ olarak $-1$ katsayısıyla ulaşılır, bu yüzden bu üs sadeleşir. $AA' = [1+2i] - [1-2i] + [i] + [-i]$ elde ederiz. Baş üs $1 + 2i = (1+i) + i$'dir ve katsayısı $1 \cdot 1$'dir.
:::

::: check chk:dlwt-ring
1. $([\sqrt2] - [0])([\sqrt2] + [0])$ çarpımını hesaplayın ve iki tarafın değerlerini karşılaştırın.
2. $2$, $1 + 5i$, $2 - i$, $1 - 5i$ sayılarını en küçükten en büyüğe doğru sıralayın.
3. $AA' = [0]$ olsun. $A$'nın yalnızca bir terimi olduğunu gösterin. (En küçük üslere de bakın.)
:::
