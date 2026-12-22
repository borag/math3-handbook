---
title: Bir tamlık bölgesinde bölünebilirlik
source: content/A4-rings/04-factorization-domains/01-ufd-divisibility.md
source_hash: "bc09a948"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $R$ her zaman bir [[integral-domain|tamlık bölgesi]]dir: $1 \neq 0$ olan ve sıfır böleni bulunmayan değişmeli bir halka. @prop:idom-cancellation içindeki sadeleştirme kuralı geçerlidir: $ab = ac$ ve $a \neq 0$ ise $b = c$ olur. Bu kuralı sürekli kullanırız.

## Bölenler ve idealler

$R$ içindeki $a$ ve $b$ için, $R$ içinde bir $c$ ile $a = bc$ oluyorsa $b$, $a$'yı [[divides|böler]] deriz ve $b \mid a$ yazarız. Bu, F1'deki tam sayılar için verilen tanımdır; yalnızca $\mathbb{Z}$ yerine $R$ vardır. Her tersinir eleman her elemanı böler, çünkü $a = u(u^{-1}a)$ olur. $1$'i bölen elemanlar tam olarak tersinir elemanlardır.

Bölünebilirlik, [[principal-ideal|esas idealler]] hakkında bir ifadedir. $(a) = \{ra : r \in R\}$ kümesinin $a$'nın katlarından oluştuğunu hatırlayın.

::: proposition prop:ufd-divides-ideal (İdeallerin kapsanması olarak bölünebilirlik)
$R$ içindeki $a$ ve $b$ için, ancak ve ancak $(a) \subseteq (b)$ ise $b \mid a$ olur.
:::

::: proof
$a = bc$ ise $a$'nın her $ra = (rc)b$ katı $b$'nin de katıdır, bu yüzden $(a) \subseteq (b)$ olur. Tersine, $(a) \subseteq (b)$ ise $a \in (b)$ olur, yani bir $c$ için $a = cb$ olur.
:::

::: lean prop:ufd-divides-ideal
:::

Demek ki bir bölen daha büyük bir ideal verir. $\mathbb{Z}$ içinde $2 \mid 6$ ve $(6) \subseteq (2)$ olur: 6'nın katları 2'nin katlarının arasındadır. İlk bakışta kapsama ters yöndedir, bu yüzden bunu “$(6)$ daha küçük bir kümedir” diye okuyun.

## İlişkili elemanlar

::: definition def:ufd-associates (İlişkili elemanlar)
$R$ içindeki $a$ ve $b$ elemanlarına, $R$'nin bir tersinir $u$ elemanı için $a = ub$ oluyorsa **ilişkili elemanlar** (associates) denir ve $a \sim b$ yazılır.
:::

::: lean def:ufd-associates
:::

Tersinir elemanlar bir grup oluşturduğu için $\sim$ bağıntısı bir denklik bağıntısıdır. İlişkili elemanlar birbirini böler: $a = ub$ ve $b = u^{-1}a$.

::: proposition prop:ufd-associates-ideal (İlişkili elemanlar ve idealler)
Bir $R$ tamlık bölgesindeki $a$ ve $b$ için şunlar denktir: $a \sim b$; $a \mid b$ ve $b \mid a$; $(a) = (b)$.
:::

::: proof
İlişkili elemanların birbirini böldüğünü gösterdik ve @prop:ufd-divides-ideal gereğince ikinci ve üçüncü koşullar aynıdır. $a = bc$ ve $b = ad$ olsun. O zaman $a = adc$ olur. $a = 0$ ise $b = ad = 0$ ve $a = 1 \cdot b$ olur. $a \neq 0$ ise sadeleştirme $dc = 1$ verir, yani $c$ tersinirdir ve $a \sim b$ olur.
:::

::: lean prop:ufd-associates-ideal
:::

İspat sadeleştirmeyi kullanır. Sıfır bölenleri olan bir halkada, bir idealin iki üreteci ilişkili olmak zorunda değildir, ama bu bölümde böyle halkalar yer almaz.

::: example ex:ufd-associates (Üç halkada ilişkili elemanlar)
1. $\mathbb{Z}$ içinde tersinir elemanlar $\pm 1$'dir, bu yüzden $n$'nin ilişkili elemanları $n$ ve $-n$'dir. Sıfırdan farklı her sınıfın tek bir pozitif elemanı vardır.
2. Bir $F$ cismi üzerinde $F[x]$ içinde tersinir elemanlar sıfırdan farklı sabitlerdir (A2, Bölüm 5). Yani $f$'nin ilişkili elemanları, $c \neq 0$ olmak üzere $cf$ çarpımlarıdır. Sıfırdan farklı her sınıfın tek bir monik elemanı vardır.
3. $\mathbb{Z}[i]$ içinde tersinir elemanlar $1$, $i$, $-1$ ve $-i$'dir (@prop:idom-units-norm). Yani $z$'nin $z$, $iz$, $-z$ ve $-iz$ olmak üzere dört ilişkili elemanı vardır. $i$ ile çarpmak düzlemi çeyrek tur döndürür, bu yüzden bu dört eleman $0$ çevresinde bir kare oluşturur (@fig:ufd-associates). Bunlardan tek biri $\operatorname{Re} z > 0$, $\operatorname{Im} z \geq 0$ çeyrek düzleminde bulunur.
:::

::: figure fig:ufd-associates {fig=a4-ufd-associates width=0.75}
$\mathbb{Z}[i]$ içinde $3 + 2i$'nin dört ilişkili elemanı: $3 + 2i$, $i(3 + 2i) = -2 + 3i$, $-3 - 2i$ ve $2 - 3i$. Bunlar merkezi $0$ olan bir karenin köşeleridir. Boyalı çeyrek düzlem, sıfırdan farklı her Gauss tam sayısının tek bir ilişkili elemanını içerir.
:::

Bu halkaların her birinde, ilişkili elemanların her sınıfı için bir normal biçim seçeriz: pozitif tam sayı, monik polinom, boyalı çeyrek düzlemdeki Gauss tam sayısı. O zaman “çarpanlara ayırma, ilişkili elemanlar farkıyla tektir” gibi bir ifade, “normal biçimlere ayırma, öndeki bir tersinir eleman farkıyla tektir” ifadesine dönüşür.

## En büyük ortak bölenler

::: definition def:ufd-gcd (En büyük ortak bölen)
$a$ ve $b$, $R$'nin elemanları olsun. $R$'nin bir $d$ elemanı için $d \mid a$ ve $d \mid b$ ise ve $a$ ile $b$'nin her $c$ ortak böleni $d$'yi bölüyorsa, $d$'ye $a$ ile $b$'nin bir **en büyük ortak bölen**i (greatest common divisor) denir.
:::

::: lean def:ufd-gcd
:::

Burada “en büyük”, “bölünebilirlik bakımından en büyük” demektir, büyüklük bakımından değil. $d$ ve $d'$ ikisi de en büyük ortak bölen ise $d \mid d'$ ve $d' \mid d$ olur, dolayısıyla @prop:ufd-associates-ideal gereğince $d \sim d'$ olur. Yani en büyük ortak bölen, ilişkili elemanlar farkıyla tektir ve bunlardan herhangi biri için $\gcd(a, b)$ yazarız. $\mathbb{Z}$ içinde $\gcd(12, 18)$, $6$ ya da $-6$'dır ve F1 pozitif olanı seçer.

Tanım bir en büyük ortak bölenin var olduğunu söylemez ve bazı tamlık bölgelerinde böyle bir eleman yoktur.

::: example ex:ufd-no-gcd (En büyük ortak böleni olmayan iki eleman)
$\mathbb{Z}[\sqrt{-5}]$ içinde $a = 6$ ve $b = 2(1 + \sqrt{-5})$ olsun. $6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ olduğu için hem $2$ hem de $1 + \sqrt{-5}$, $a$ ve $b$'yi böler. $d$'nin $a$ ile $b$'nin bir en büyük ortak böleni olduğunu varsayalım. Çarpımsal olan (@prop:idom-norm-multiplicative) $N(x + y\sqrt{-5}) = x^2 + 5y^2$ normunu kullanırız.

- $d$, $6$'yı ve $2 + 2\sqrt{-5}$'i böler, bu yüzden $N(d)$, $N(6) = 36$'yı ve $N(2 + 2\sqrt{-5}) = 24$'ü böler. Yani $N(d)$, 12'yi böler.
- $2 \mid d$ ve $(1 + \sqrt{-5}) \mid d$ olduğundan $4 \mid N(d)$ ve $6 \mid N(d)$ olur. Yani 12, $N(d)$'yi böler.

Böylece $N(d) = 12$ olur. Ama $x^2 + 5y^2 = 12$ denkleminin tam sayılarda çözümü yoktur: $y = 0$ için $x^2 = 12$, $y = \pm 1$ için $x^2 = 7$ olur ve $\lvert y \rvert \geq 2$ için norm en az 20'dir. Yani $6$ ile $2 + 2\sqrt{-5}$'in en büyük ortak böleni yoktur.
:::

Sonraki kısımlar, bu bölümün iyi halkalarında en büyük ortak bölenlerin var olduğunu ve bir esas ideal bölgesinde Bézout özdeşliğini sağladıklarını gösterir.

::: check chk:ufd-divisibility
1. $\mathbb{Z}[i]$ içinde $2 - i$'nin ilişkili elemanlarını listeleyin ve $\operatorname{Re} z > 0$, $\operatorname{Im} z \geq 0$ çeyrek düzlemindeki elemanı bulun.
2. $\mathbb{Z}[i]$ içinde $1 + i$, $3 + 5i$'yi böler mi? $2 + i$ böler mi?
3. $\mathbb{Q}[x]$ içinde hangi elemanlar $2x^2 - 4$'ün ilişkili elemanlarıdır? Hangisi monik?
4. $\mathbb{Z}[i]$'nin idealleri olarak $(1 + i) = (1 - i)$ olduğunu gösterin.
:::
