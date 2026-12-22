---
title: Esas ideal bölgeleri
source: content/A4-rings/04-factorization-domains/04-ufd-pid.md
source_hash: "53591517"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, $\mathbb{Z}$'nin her idealinin esas olduğunu gösterdi (@thm:rng-ideals-of-z). İspat, mutlak değeri en küçük olan sıfırdan farklı bir eleman aldı ve ona böldü. Aynı ispat her Öklid bölgesinde işe yarar.

::: definition def:ufd-pid (Esas ideal bölgesi)
Her ideali esas olan bir tamlık bölgesine **esas ideal bölgesi** (principal ideal domain) ya da kısaca PID denir: her $I$ ideali, $R$ içindeki bir $d$ için $(d)$'dir.
:::

::: lean def:ufd-pid
:::

::: theorem thm:ufd-euclidean-pid (Öklid bölgesi bir PID'dir)
Her Öklid bölgesi bir esas ideal bölgesidir.
:::

::: proof
$I$, $R$ Öklid bölgesinin bir ideali olsun. $I = \{0\}$ ise $I = (0)$ olur. Aksi durumda $I$ içinden $\delta$ değeri en küçük olan $d \neq 0$ elemanını seçin. O zaman $(d) \subseteq I$ olur. $I$ içindeki bir $a$ için bölme yapın: $a = qd + r$, burada $r = 0$ ya da $\delta(r) < \delta(d)$. Şimdi $r = a - qd$ elemanı $I$ içindedir, bu yüzden $\delta(r) < \delta(d)$ olması $d$'nin seçimiyle çelişirdi. Yani $r = 0$ ve $a \in (d)$ olur. Böylece $I = (d)$ bulunur.
:::

::: lean thm:ufd-euclidean-pid
:::

Demek ki $\mathbb{Z}$, $F[x]$ ve $\mathbb{Z}[i]$ esas ideal bölgeleridir. Her ideal, sıfırdan farklı elemanlarından büyüklüğü en küçük olan herhangi biri tarafından üretilir: en küçük pozitif tam sayı, derecesi en küçük bir polinom, normu en küçük bir Gauss tam sayısı.

::: example ex:ufd-not-pid (PID olmayan üç tamlık bölgesi)
1. $\mathbb{Z}[x]$ içinde $(2, x)$ ideali esas değildir (@exr:rquo-2x-not-principal).
2. Bir $F$ cismi üzerinde $F[x, y]$ içinde $(x, y)$ ideali esas değildir. Bir üreteç $x$'i ve $y$'yi bölerdi, bu yüzden sıfırdan farklı bir sabit olurdu ve ideal $1$'i içerirdi. Ama $(x, y)$ içindeki her elemanın sabit terimi $0$'dır.
3. $\mathbb{Z}[\sqrt{-5}]$ içinde $P = (2, 1 + \sqrt{-5})$ ideali esas değildir. $P = (d)$ olsaydı $d$, $2$'yi ve $1 + \sqrt{-5}$'i bölerdi. Bu durumda $N(d)$, 4'ü ve 6'yı böler ve $N(d)$ 1 ya da 2 olur. Hiçbir elemanın normu 2 değildir, bu yüzden $d = \pm 1$ olur ve $P$ bütün halka olur. Ama $a + b\sqrt{-5} \mapsto \overline{a + b}$ dönüşümü, $\mathbb{F}_2$'ye giden örten bir halka homomorfizmasıdır ve $2$ ile $1 + \sqrt{-5}$ elemanlarını $\bar 0$'a, $1$'i $\bar 1$'e gönderir. Yani $1 \notin P$.
:::

Bu örneğin 3. maddesindeki dönüşüm bir homomorfizmadır, çünkü $\sqrt{-5}$, $\bar 1$'e gider ve $(\sqrt{-5})^2 = -5$, $\bar 1 = \bar 1^2$'ye gider. @sec:ufd-failure kısmı $P$ idealine geri döner.

## Bir PID'de en büyük ortak bölenler ve Bézout

Bir PID'de en büyük ortak bölen, hiçbir algoritma kullanmadan bir idealden gelir.

::: proposition prop:ufd-pid-bezout (Bir PID'de en büyük ortak bölenler)
$R$ bir PID olsun ve $a$ ile $b$, $R$'nin elemanları olsun. $d$, $(a, b) = \{sa + tb : s, t \in R\}$ idealinin bir üreteci olsun. O zaman $d$, $a$ ile $b$'nin bir en büyük ortak bölenidir ve $R$ içindeki bazı $s$ ve $t$ için $d = sa + tb$ olur.
:::

::: proof
$d \in (a, b)$ olduğu için bazı $s$ ve $t$ için $d = sa + tb$ olur. $a \in (d)$ ve $b \in (d)$ olduğu için $d$, $a$'yı ve $b$'yi böler. $c$, $a$'yı ve $b$'yi bölüyorsa $c$, $sa + tb = d$'yi de böler.
:::

::: lean prop:ufd-pid-bezout
:::

Yani “$\gcd(a, b) = 1$” demek $(a, b) = R$ demektir: bir $sa + tb$ bileşimi $1$'e eşittir. Böyle $a$ ve $b$ elemanlarına, F1'deki gibi, [[coprime|aralarında asal]] denir.

## Bir PID'de indirgenemez elemanlar

Bir PID'de indirgenemez elemanlar, $\mathbb{Z}$'deki asal sayılar gibi davranır.

::: proposition prop:ufd-pid-irreducible-maximal (Bir PID'de indirgenemez elemanlar)
$R$ bir PID ve $p$, $R$'nin indirgenemez bir elemanı olsun. O zaman $(p)$ bir maksimal idealdir. Dolayısıyla $(p)$ bir asal idealdir, $p$ bir asal elemandır ve $R/(p)$ bir cisimdir.
:::

::: proof
$p$ tersinir olmadığı için $(p) \neq R$ olur. $J$, $(p) \subseteq J \subseteq R$ koşulunu sağlayan bir ideal olsun. O zaman bir $d$ için $J = (d)$ olur ve $p \in (d)$ olduğundan $p = dc$ yazılır. $p$ indirgenemez olduğu için $d$ ya da $c$ tersinirdir. $d$ tersinirse $J = R$ olur. $c$ tersinirse $d = c^{-1}p$ olur ve $J = (p)$ bulunur. Yani $(p)$ maksimaldir. @prop:rquo-maximal-is-prime gereğince asaldır, bu yüzden @prop:ufd-prime-ideal gereğince $p$ asaldır ve @thm:rquo-prime-maximal gereğince $R/(p)$ bir cisimdir.
:::

::: lean prop:ufd-pid-irreducible-maximal
:::

Demek ki bir PID'de “indirgenemez” ve “asal” sözcükleri elemanlar için aynı anlama gelir ve $p$ indirgenemez olmak üzere $(p)$ idealleri maksimaldir. @exr:ufd-pid-prime-maximal, bir PID'nin sıfırdan farklı her asal idealinin bu biçimde olduğunu gösterir. Polinomlar için bu şu sonucu verir.

::: corollary cor:ufd-polynomial-field (F[x]'in idealleri)
$F$ bir cisim olsun. O zaman $F[x]$ bir PID'dir. Sıfırdan farklı asal idealleri, $f$ indirgenemez olmak üzere $(f)$ idealleridir, hepsi maksimaldir ve her birinin tek bir monik üreteci vardır.
:::

::: proof
$F[x]$ Öklid bölgesidir, bu yüzden @thm:ufd-euclidean-pid gereğince bir PID'dir. Sıfırdan farklı bir $(f)$ ideali, ancak ve ancak $f$ bir asal elemansa asaldır (@prop:ufd-prime-ideal). Bu da @prop:ufd-prime-irreducible ve @prop:ufd-pid-irreducible-maximal ile ancak ve ancak $f$ indirgenemezse olur. O zaman $(f)$ maksimaldir. $(f)$'nin üreteçleri, $c \neq 0$ olmak üzere $cf$ ilişkili elemanlarıdır ve bunlardan tek biri moniktir.
:::

::: lean cor:ufd-polynomial-field
:::

Bu sonuç @prop:rquo-irreducible-maximal ile uyuşur. O önerme, $F[x]/(f)$'nin ancak ve ancak $f$ indirgenemezse bir cisim olduğunu bulmuştu.

## Öklid fonksiyonu olmayan bir PID

Her PID'nin Öklid bölgesi olduğu doğru değildir. Standart örnek şu halkadır:
$$ \mathbb{Z}\Bigl[\tfrac{1 + \sqrt{-19}}{2}\Bigr] = \Bigl\{ a + b \, \tfrac{1 + \sqrt{-19}}{2} : a, b \in \mathbb{Z} \Bigr\} . $$
Motzkin 1949'da bu halkanın hiç Öklid fonksiyonu olmadığını gösterdi [@motzkin1949]. Her idealinin esas olduğunu ispatlamak için kalanlı bölmeden daha zayıf bir ölçüt gerekir. Campoli her iki olgunun kısa bir ispatını verir [@campoli1988] ve @exr:ufd-motzkin, Motzkin'in argümanını izler. Sonucu söyleriz ama kullanmayız.

::: check chk:ufd-pid
1. $\mathbb{Z}$'nin $(4, 6)$ idealinin ve $\mathbb{Q}[x]$'in $(x^2 - 1, x^2 - 3x + 2)$ idealinin bir üretecini bulun.
2. $\mathbb{Z}[i]$'nin $(5, 3 + i)$ idealinin bir üretecini bulun.
3. $\mathbb{Z}[i]/(3)$ bir cisim midir? $\mathbb{Z}[i]/(5)$ bir cisim midir?
4. Her cismin bir PID olduğunu gösterin. Bir cismin hangi elemanları indirgenemezdir?
:::
