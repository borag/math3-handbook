---
title: "Radikal ve yarı basit cebirler"
source: content/A9-lie-algebras/03-nilpotent-solvable/08-nsol-semisimple.md
source_hash: "8776e984"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k$ cismi, $\mathbb{C}$ üzerinde olan örneklere kadar herhangi bir cisimdir.

::: definition def:nsol-semisimple (Yarı basit Lie cebiri)
Sonlu boyutlu bir $L$ Lie cebirine, $L \ne 0$ ve $\operatorname{Rad} L = 0$ ise **yarı basit Lie cebiri** (semisimple Lie algebra) denir.
:::

::: lean def:nsol-semisimple
:::

::: example ex:nsol-semisimple-examples (Yarı basit olanlar ve olmayanlar)
1. $L$, Bölüm 1'deki gibi basit olsun: $L$ değişmeli değildir ve idealleri yalnızca $0$ ve $L$'dir. O zaman $[L, L]$ sıfırdan farklı bir idealdir, dolayısıyla $[L, L] = L$ olur ve her $i$ için $L^{(i)} = L$ olur. Demek ki $L$ çözülebilir değildir ve $\operatorname{Rad} L$, $0$'dır. Böylece her basit Lie cebiri yarı basittir. Özel olarak $k$'nin karakteristiği $2$'den farklıyken $\mathfrak{sl}_2$ yarı basittir.
2. $\mathfrak{b}_n$ ya da $\mathfrak{n}_n$ gibi çözülebilir bir $L \ne 0$ cebiri için $\operatorname{Rad} L = L$'dir, dolayısıyla cebir yarı basit değildir.
3. $kI$ skaler matrisleri $\mathfrak{gl}_n$'nin değişmeli bir idealini oluşturur, dolayısıyla $\mathfrak{gl}_n$ yarı basit değildir.
:::

::: pitfall
Madde 1'deki, karakteristik üzerine olan varsayım önemlidir. $k$'nin karakteristiği $2$ ise $\mathfrak{sl}_2$'de $[h, e] = 2e = 0$ ve $[h, f] = -2f = 0$, ayrıca $[e, f] = h$ olur. Demek ki $h$ merkezîdir ve $\mathfrak{sl}_2$, Heisenberg cebiridir. Nilpotenttir ve $\operatorname{Rad} \mathfrak{sl}_2 = \mathfrak{sl}_2$'dir.
:::

::: proposition prop:nsol-quotient-semisimple (Radikale göre bölüm cebiri) {lean="none: Mathlib has the radical but does not state that the quotient by it is semisimple"}
$L$, çözülebilir olmayan sonlu boyutlu bir Lie cebiri olsun. O zaman $L/\operatorname{Rad} L$ yarı basittir.
:::

::: proof
$R = \operatorname{Rad} L$ yazın. $L$ çözülebilir olmadığından $R \ne L$'dir, dolayısıyla $L/R \ne 0$'dır. $\bar{J}$, $L/R$'nin çözülebilir bir ideali olsun. Bölüm 1'deki idealler eşlemesi gereğince, $L$'nin $R$'yi içeren bir $J$ ideali için $\bar{J} = J/R$'dir. $R$ de $J/R$ de çözülebilirdir, dolayısıyla @prop:nsol-solvable-closed önermesinin 3. maddesi gereğince $J$ çözülebilirdir. Demek ki $J \subseteq R$ ve $\bar{J} = 0$ olur.
:::

::: proposition prop:nsol-no-abelian (Değişmeli ideal yoktur)
$L \ne 0$ sonlu boyutlu bir Lie cebiri olsun. O zaman $L$, ancak ve ancak $L$'nin sıfırdan farklı hiçbir değişmeli ideali yoksa yarı basittir.
:::

::: proof
Değişmeli bir ideal çözülebilirdir, dolayısıyla $\operatorname{Rad} L$'nin içindedir. Böylece $L$ yarı basitse her değişmeli ideal $0$'dır. Tersine, $R = \operatorname{Rad} L \ne 0$ olduğunu varsayın. $R$ çözülebilir olduğundan, $R^{(m+1)} = 0$ iken $0$ olmayan bir $R^{(m)}$ türetilmiş terimi vardır. Her $R^{(i)}$, $i$ üzerinden tümevarımla, $L$'nin bir idealidir, çünkü $I$ ve $J$, $L$'nin idealleri iken $[I, J]$ de $L$'nin bir idealidir (@sec:nsol-solvable). Demek ki $R^{(m)}$, $L$'nin sıfırdan farklı bir idealidir ve $[R^{(m)}, R^{(m)}] = R^{(m+1)} = 0$ eşitliği onun değişmeli olduğunu gösterir.
:::

::: lean prop:nsol-no-abelian
:::

@exr:nsol-no-abelian alıştırması değişmeli ideallerin yerine nilpotent idealleri koyar.

::: example ex:nsol-radical-gl2 (Genel doğrusal cebirin radikali)
$k = \mathbb{C}$ olsun. $\pi \colon \mathfrak{gl}_2 \to \mathfrak{sl}_2$ dönüşümünü şöyle tanımlayın:

$$
\pi(x) = x - \frac{\operatorname{tr} x}{2} I.
$$

Doğrusal ve örtendir, çekirdeği $\mathbb{C}I$'dır. $I$ merkezî olduğundan parantezlere uyar: $[\pi(x), \pi(y)] = [x, y]$'dir ve $[x, y]$'nin izi $0$'dır, dolayısıyla $\pi([x, y]) = [x, y]$ olur. Demek ki $\mathfrak{gl}_2/\mathbb{C}I \cong \mathfrak{sl}_2$'dir. Şimdi $\pi(\operatorname{Rad} \mathfrak{gl}_2)$, @prop:nsol-solvable-closed gereğince $\mathfrak{sl}_2$'nin çözülebilir bir idealidir, dolayısıyla $0$'dır. Böylece $\operatorname{Rad} \mathfrak{gl}_2 \subseteq \mathbb{C}I$ olur. $\mathbb{C}I$ doğrusu değişmeli bir idealdir, dolayısıyla $\operatorname{Rad} \mathfrak{gl}_2 = \mathbb{C}I$'dır (@fig:nsol-radical). Burada vektör uzayları olarak $\mathfrak{gl}_2 = \mathfrak{sl}_2 \oplus \mathbb{C}I$'dır ve $\mathfrak{sl}_2$, bölüm cebirinin üzerine giden bir alt cebirdir.
:::

::: figure fig:nsol-radical {fig=a9-nsol-radical width=0.9}
$4$ boyutlu bir kutu olarak $\mathfrak{gl}_2$ cebiri; $1$ boyutlu $\mathbb{C}I$ radikaline ve $3$ boyutlu $\mathfrak{sl}_2$ alt cebirine kesilmiştir. $\pi$ etiketli bir ok, $\mathfrak{gl}_2$'yi $\mathfrak{sl}_2$ üzerine götürür ve $\mathbb{C}I$'yı $0$'a gönderir.
:::

$\mathfrak{gl}_2$'nin parçalanışı, Levi'nin genel bir teoreminin özel bir durumudur. $L$, karakteristiği $0$ olan bir cisim üzerinde sonlu boyutlu bir Lie cebiri olsun. O zaman Levi teoremi, $L$'nin, vektör uzayları olarak $L = S \oplus \operatorname{Rad} L$ olan bir $S$ alt cebiri olduğunu söyler. Böyle bir $S$, $S \cap \operatorname{Rad} L = 0$ çekirdeğiyle $L/\operatorname{Rad} L$ üzerine gider, dolayısıyla $S$, $L/\operatorname{Rad} L$'ye izomorftur. @prop:nsol-quotient-semisimple gereğince $S$ ya $0$'dır ya da yarı basittir. Teoremi ispatsız ifade ediyoruz. Bir ispatı [@jacobson1962] kaynağındadır. Bölüm 5, tam indirgenebilirlik üzerine Weyl teoremiyle birlikte ona geri döner.

Sıradaki örneğin gösterdiği gibi, $S$ alt cebiri $\operatorname{Rad} L$ ile değişmeli olmak zorunda değildir. Demek ki $L$, Lie cebirleri olarak $S$ ve $\operatorname{Rad} L$'nin direkt toplamı olmak zorunda değildir.

::: example ex:nsol-levi-affine (Çarpım olmayan bir Levi parçalanışı)
$\mathbb{C}$ üzerinde $\mathfrak{gl}_3$'te $L$, sol üst köşesinde bir $a \in \mathfrak{sl}_2$ bloğu olan matrislerin kümesi olsun. $3$. sütunda köşegenin yukarısındaki elemanlar serbesttir ve bütün öteki elemanlar $0$'dır. $V$, $E_{13}$ ve $E_{23}$'ün gerdiği uzay, $S$ de $\mathfrak{sl}_2$'nin bloktaki kopyası olsun. $a \in S$ için $[a, E_{i3}]$ parantezi, $3$. sütuna yerleştirilmiş $a e_i$ sütunudur ve $[E_{13}, E_{23}] = 0$'dır. Demek ki $V$ değişmeli bir idealdir ve $L/V \cong \mathfrak{sl}_2$'dir. @ex:nsol-radical-gl2 örneğindeki gibi $\operatorname{Rad} L = V$ ve $L = S \oplus V$ olur. Ama $[E_{11} - E_{22}, E_{13}] = E_{13}$'tür, dolayısıyla $S$, $V$ üzerinde $\mathbb{C}^2$ doğal modülü üzerindeki gibi etki eder ve $[S, V] = V$ olur.
:::

::: check chk:nsol-semisimple
1. @prop:nsol-dim-three önermesindeki $L_\mu$ cebiri yarı basit midir? Radikalini verin.
2. $z$ merkezî olmak üzere $L = \mathfrak{sl}_2 \oplus \mathbb{C}z$ olsun. $\operatorname{Rad} L$'yi bulun.
3. Yarı basit bir $L$ için $Z(L) = 0$ olduğunu gösterin.
:::
