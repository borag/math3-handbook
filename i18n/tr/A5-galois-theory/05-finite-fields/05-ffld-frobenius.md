---
title: Frobenius otomorfizması
source: content/A5-galois-theory/05-finite-fields/05-ffld-frobenius.md
source_hash: "de48cbf0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A4'te $\operatorname{Fr}(a) = a^p$ Frobenius dönüşümü, karakteristik $p$ iken bir halka homomorfizması olarak karşımıza çıkmıştı. Sonlu bir cisimde ise bundan fazlasıdır: bir otomorfizmadır ve kuvvetleri tüm otomorfizmaları verir.

## Otomorfizma grubu devirlidir

::: definition def:ffld-frobenius (Frobenius otomorfizması)
$q = p^n$ olsun. $\mathbb{F}_q$ cisminin **Frobenius otomorfizması** (Frobenius automorphism), $\operatorname{Fr} : \mathbb{F}_q \to \mathbb{F}_q$, $\operatorname{Fr}(a) = a^p$ dönüşümüdür.
:::

::: lean def:ffld-frobenius
:::

Bu ad hemen hak edilir. @prop:idom-frobenius-hom gereğince $\operatorname{Fr}$ bir halka homomorfizmasıdır. Cisimler arasındaki her homomorfizma birebir olduğundan (@prop:fext-hom-injective) $\operatorname{Fr}$ de birebirdir. Sonlu bir kümeyi kendisine taşıyan birebir bir dönüşüm örtendir. Fermat'nın küçük teoremi gereğince $\mathbb{F}_p$'nin her elemanını sabit bırakır. Demek ki $\operatorname{Fr}$, $\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)$ grubunun bir elemanıdır. Sonlu cisimlerin mükemmel olmasının nedeni de budur (@thm:sepn-perfect-fields).

::: theorem thm:ffld-galois-cyclic (Sonlu bir cismin otomorfizmaları)
$q = p^n$ olsun. $\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)$ grubu, $\operatorname{Fr}$ tarafından üretilen, mertebesi $n$ olan bir devirli gruptur. Daha genel olarak, $m$ sayısı $n$'yi bölüyorsa $\operatorname{Aut}(\mathbb{F}_{p^n}/\mathbb{F}_{p^m})$, $\operatorname{Fr}^m$ tarafından üretilen, mertebesi $n/m$ olan bir devirli gruptur.
:::

::: proof
$\operatorname{Fr}^k$ kuvveti $a \mapsto a^{p^k}$ dönüşümüdür. @prop:ffld-roots-xq gereğince her $a$ için $\operatorname{Fr}^n(a) = a^{p^n} = a$ olur, yani $\operatorname{Fr}^n$ birim dönüşümdür. $0 < k < n$ olan bir $k$ için $\operatorname{Fr}^k$ birim dönüşüm olsaydı, $p^n$ elemanın hepsi $x^{p^k} - x$ polinomunun kökü olurdu. Oysa bu polinomun en çok $p^k$ kökü vardır. Demek ki $\operatorname{Fr}$'nin mertebesi tam olarak $n$'dir.

Öbür yandan $\mathbb{F}_q$, kökleri birbirinden farklı olan $x^q - x$ polinomunun parçalanma cismidir. @thm:splf-aut-bound gereğince $\lvert\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)\rvert \leq [\mathbb{F}_q : \mathbb{F}_p] = n$ olur. $\operatorname{Fr}$'nin $n$ kuvveti grubun tamamını doldurur.

İkinci iddia için: bir otomorfizma $\mathbb{F}_{p^m}$'yi ancak ve ancak, her $a \in \mathbb{F}_{p^m}$ için $a^{p^k} = a$ olacak biçimde bir $\operatorname{Fr}^k$ ise, yani $m \mid k$ ise sabit bırakır. Son adım şu nedenle doğrudur: birinci iddia $\mathbb{F}_{p^m}$'ye uygulanırsa $\operatorname{Fr}$'nin $\mathbb{F}_{p^m}$ üzerindeki mertebesi $m$ çıkar. $m \mid k$ olan $\operatorname{Fr}$ kuvvetleri, $\operatorname{Fr}^m$ tarafından üretilen, mertebesi $n/m$ olan alt grubu oluşturur.
:::

::: lean thm:ffld-galois-cyclic
:::

Demek ki $\lvert\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)\rvert = [\mathbb{F}_q : \mathbb{F}_p]$ olur ve @prop:sepn-aut-equality gereğince $\mathbb{F}_q/\mathbb{F}_p$ genişlemesi normal ve ayrılabilirdir. Bunu doğrudan da görebilirdik: $\mathbb{F}_q$ bir parçalanma cismidir ve $\mathbb{F}_p$ mükemmeldir. Bölüm 6 böyle bir genişlemeye Galois genişlemesi diyecek ve bu teorem onun Galois grubunun $\mathbb{Z}/n\mathbb{Z}$ olduğunu söyler.

::: example ex:ffld-frob-f9 (Dokuz elemanlı cisimde Frobenius eşlenik almadır)
$\mathbb{F}_9 = \mathbb{F}_3[i]$ cisminde $\operatorname{Fr}(a + bi) = (a + bi)^3 = a^3 + b^3i^3 = a - bi$ olur, çünkü $a^3 = a$, $b^3 = b$ ve $i^3 = -i$'dir. Yani $\operatorname{Fr}$ karmaşık eşlenik almadır ve sabit cismi $\mathbb{F}_3$'tür. $\operatorname{Aut}(\mathbb{C}/\mathbb{R})$ gibi, $\operatorname{Aut}(\mathbb{F}_9/\mathbb{F}_3)$ grubunun da iki elemanı vardır: birim dönüşüm ve eşlenik alma.
:::

## Eşlenikler

Bir elemanın eşlenikleri, minimal polinomunun öbür kökleridir. Sonlu bir cisim üzerinde bunlar, elemanın $\operatorname{Fr}$ kuvvetleri altındaki görüntüleridir.

::: proposition prop:ffld-conjugates (Eşlenikler ve Frobenius dönüşümü) {lean="none: the proof is long and is left to a later pass"}
$a \in \mathbb{F}_{p^n}$ olsun ve $d$, $a^{p^k} = a$ olan en küçük $k \geq 1$ olsun. O zaman:

1. $a, a^p, a^{p^2}, \dots, a^{p^{d-1}}$ elemanları birbirinden farklıdır;
2. $a$'nın $\mathbb{F}_p$ üzerindeki minimal polinomu, derecesi $d$ olan $g = (x - a)(x - a^p)\cdots(x - a^{p^{d-1}})$ polinomudur;
3. $\mathbb{F}_p(a) = \mathbb{F}_{p^d}$ olur ve $d$, $n$'yi böler.
:::

::: proof
1. $0 \leq i < j < d$ için $a^{p^i} = a^{p^j}$ olsaydı, $\operatorname{Fr}^n = \mathrm{id}$ olduğundan $\operatorname{Fr}^{n - i}$ uygulanırdı. Bu, $0 < j - i < d$ olmak üzere $a = a^{p^{j-i}}$ verirdi ve $d$'nin seçimiyle çelişirdi.
2. $\operatorname{Fr}$, $g$'nin $d$ kökünü devirli olarak permüte eder, çünkü $\operatorname{Fr}(a^{p^{d-1}}) = a^{p^d} = a$'dır. Bu yüzden $g$'nin her katsayısına $\operatorname{Fr}$ uygulamak, aynı çarpanların başka bir sırayla çarpımını, yani yine $g$'yi verir. $\operatorname{Fr}$ ile sabit kalan bir katsayı $x^p - x$ polinomunun köküdür, dolayısıyla $\mathbb{F}_p$'dedir. Böylece $g \in \mathbb{F}_p[x]$ ve $g(a) = 0$ olur, yani $a$'nın minimal polinomu $m$, $g$'yi böler. Tersine, her $a^{p^i}$ elemanı $m$'nin köküdür, çünkü $m(a^{p^i}) = \operatorname{Fr}^i(m(a)) = 0$'dır. Demek ki $g$'nin $d$ farklı kökünün hepsi $m$'nin de köküdür ve $m = g$ olur.
3. @thm:fext-degree-minpoly gereğince $[\mathbb{F}_p(a) : \mathbb{F}_p] = \deg g = d$ olur. Dolayısıyla $\mathbb{F}_p(a)$ cisminin $p^d$ elemanı vardır ve @thm:ffld-subfields gereğince $d$, $n$'yi böler.
:::

Önerme, @ex:splf-kronecker-f2 örneğini açıklar. $\mathbb{F}_2$ üzerinde $\beta$, indirgenemez $x^3 + x + 1$ kübik polinomunun bir kökü ise eşlenikleri $\beta^2$ ve $\beta^4$'tür. Sonlu bir cisim üzerinde indirgenemez bir polinomun bir kökünü eklemek, köklerin hepsini eklemek demektir.

::: example ex:ffld-orbits-f16 (On altı elemanlı cisimde Frobenius yörüngeleri)
@ex:ffld-f16 örneğindeki $\mathbb{F}_{16}$ cisminde $\operatorname{Fr}(\alpha^k) = \alpha^{2k}$ olur ve üsler 15 modülünde alınır. Yörüngeler, üsler ikiyle çarpılarak bulunur:
$$ \{0\},\ \{1\},\ \{\alpha^5, \alpha^{10}\},\ \{\alpha, \alpha^2, \alpha^4, \alpha^8\},\ \{\alpha^3, \alpha^6, \alpha^{12}, \alpha^9\},\ \{\alpha^7, \alpha^{14}, \alpha^{13}, \alpha^{11}\} . $$
@prop:ffld-conjugates gereğince $\mathbb{F}_2$ üzerindeki minimal polinomlar $x$, $x + 1$, $x^2 + x + 1$, $x^4 + x + 1$, $x^4 + x^3 + x^2 + x + 1$ ve $x^4 + x^3 + 1$'dir. $\alpha^3$ yörüngesi için: mertebesi 5'tir, dolayısıyla $(x^5 - 1)/(x - 1)$ polinomunun köküdür. $\alpha^7 = \alpha^{-8}$ yörüngesi için: $x^4 + x + 1$ polinomunun köklerinin tersleri, ters çevrilmiş $x^4 + x^3 + 1$ polinomunun kökleridir. @fig:ffld-frobenius içindeki resim altı devri gösterir.
:::

::: figure fig:ffld-frobenius {fig=a5-ffld-frobenius width=0.95}
$\mathbb{F}_{16}$ cisminin $a \mapsto a^2$ Frobenius otomorfizması, on altı elemanının bir permütasyonu olarak, $\alpha$'nın üsleriyle yazılmıştır. İki sabit noktası (0 ve 1), uzunluğu 2 olan bir devri ve uzunluğu 4 olan üç devri vardır. İlk üç devir birlikte $\mathbb{F}_4$ alt cismini oluşturur. Her devir, $\mathbb{F}_2$ üzerinde bir indirgenemez polinomun köklerinin kümesidir.
:::

Her yörüngenin uzunluğu 4'ü böler ve uzunluğu 1 ya da 2 olan yörüngeler $\mathbb{F}_4$'ü oluşturur. Uzunluğu 2 olan yörünge $\mathbb{F}_4 \setminus \mathbb{F}_2$ kümesidir ve $\operatorname{Fr}^2$ bu kümenin her elemanını sabit bırakır. Bu, @thm:ffld-galois-cyclic ile uyuşur: $\operatorname{Fr}^2$, mertebesi 2 olan $\operatorname{Aut}(\mathbb{F}_{16}/\mathbb{F}_4)$ grubunu üretir.

::: check chk:ffld-frobenius
1. @ex:ffld-f8 örneğindeki $\mathbb{F}_8$ üzerinde $\operatorname{Fr}$'nin yörüngelerini ve her elemanın $\mathbb{F}_2$ üzerindeki minimal polinomunu bulun.
2. $\mathbb{F}_9$ cisminde hangi elemanlar $\operatorname{Fr}$ ile sabit kalır? $1 + i$ elemanının $\mathbb{F}_3$ üzerindeki minimal polinomu nedir?
3. $\operatorname{Fr}$'nin $\mathbb{F}_{3^{4}}$ üzerindeki mertebesi kaçtır ve $\operatorname{Fr}^2$'nin sabit cismi nedir?
:::
