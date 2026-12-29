---
title: Çözümler
source: content/F13-proof-theory/05-provably-total/solutions.md
source_hash: "624d5bb8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ptot-opening

1. “$p$'nin programı her girdide durur” cümlesini. Kulenin programı onu $t(0), t(1), \dots$ girdileriyle çağırır ve bu sayılar önceden bilinmez.
2. $F_1(3)$, $F_0$'ı dört kez uygular: $3 \to 4 \to 5 \to 6 \to 7$. $F_2(2)$, $F_1$'i üç kez uygular: $2 \to 5 \to 11 \to 23$.
3. F5'in @thm:prec-loop teoremi gereğince böyle programlar yalnızca ilkel özyinelemeli fonksiyonları hesaplar. $a$ fonksiyonu ilkel özyinelemeli değildir.
:::

::: answer chk:ptot-definition

1. B programı için 1. madde sağlanmaz: program durmaz, bu yüzden hiçbir tam fonksiyonu hesaplamaz. 2. madde de sağlanmaz, çünkü $\mathsf{PA}$'nın bütün teoremleri doğrudur ve B için $\mathrm{Tot}$ yanlıştır. C programı için 1. madde sağlanır. 2. madde sağlanmaz, çünkü C için $\mathrm{Tot}$, $\mathrm{Con}_{\mathsf{PA}}$'yı verirdi.
2. Çalışma sonlu bir hesaplamadır ve $\mathsf{PRA}$ onu satır satır kontrol eder (@thm:hilp-provable-completeness). Demek ki her $n$ için bir ispat vardır. İspatlar farklıdır, $\mathrm{Tot}(\bar{e})$ ise bütün $n$ için tek bir ispat gerektirir.
3. Hesaplanabilir $e_0, e_1, e_2, \dots$ listesi için. Bir liste olmadan $d$ fonksiyonu hesaplanabilir olmayabilir.
4. $T$ bu programın tam olduğunu ispatlamaz. Bunun için her $e_n$'nin $n$ girdisinde durduğunu bilmesi gerekirdi. Her $e_n$ için bir ispatı vardır, ama bir ispatın bir garanti olduğunu bilmez. @sec:ptot-reflection bu tür bir güvenle ilgilidir.
:::

::: answer chk:ptot-fast

1. $F_{\omega + 1}(0) = 1$ ve $F_{\omega + 1}(1) = F_\omega(F_\omega(1)) = F_\omega(7) = F_8(7)$.
2. $n = 3$'ten başlayarak, çünkü $N(\omega + 1) = 3$.
3. @eq:ptot-limit-step içindeki ikinci eşitsizlikte. $n = 1$ için $\lambda[2] \to_2 \lambda[1]$ gerekir. Burada $\lambda[2] = \omega$ ve $\lambda[1] = 4$'tür. $\omega$'dan 2 sayısıyla yapılan yürüyüş 3'e gider ve 4'e uğramaz.
4. 1\. ve 2. maddeler. 0'da her $F_m$'nin değeri 1'dir, $f(0)$ ise herhangi bir sayı olabilir. 2. maddede $A(0, 0) = 1 = F_\omega(0)$'dır, bu yüzden kesin eşitsizlik geçerli değildir.
:::

::: answer chk:ptot-hardy

1. Yürüyüş tablonun 2 numaralı satırında başlar ve 9 numaralı satırında biter. Yedi adımı vardır ve bunların altısı ardıl adımıdır. Bu, değerle uyuşur: $7 = 1 + 6$.
2. $H_{\omega^2 + \omega}(1) = H_{\omega^2}(H_\omega(1)) = F_2(3) = 63$.
3. $(\gamma + \xi)[n] = \gamma + \xi[n]$ eşitliği. Sol taraf $\omega[n] = n + 1$, sağ taraf $1 + (n + 1) = n + 2$'dir.
:::

::: answer chk:ptot-lower

1. $D$ için $\varepsilon_0$'a kadar sonlu ötesi tümevarım bir tek ispatta gerekirdi. @thm:gent-lower her kod için bir ispat verir ve bu ispatlar gittikçe daha çok sıçrama kullanır.
2. @eq:ptot-ends eşitliğindeki $D$ formülü için. İspat $\mathrm{TI}(\omega^{\omega^2} + 1, D)$'yi kullanır, çünkü $F_{\omega^2}$, $H_{\omega^{\omega^2}}$'dir.
3. @thm:ptot-fast-total teoreminin tek tek her $a$ kodu için ispatladığı $D(\hat{\omega}^a)$ cümlesi.
:::

::: answer chk:ptot-controlled

1. İlk elemanın normu 6 olabilir, demek ki en uzun dizi, uzunluğu 7 olan $6, 5, \dots, 0$ dizisidir. $n = 0$ için bütçe her zaman 0'dır. Yalnızca 0 koduna izin verilir ve uzunluk 1'dir.
2. $n \le 4$ için ilk elemanın normu en çok 5'tir. $\omega^2 \cdot 2$ kodunun normu 6'dır. $\omega^3$'ten küçük olup normu en çok 5 olan en büyük kod $\omega^2 + \omega$'dır ve bu, $\omega^2 \cdot 2$'den de küçüktür. Demek ki ilk eleman iki başlangıç için aynıdır.
3. $\hat{\eta} = \omega^5 + \omega^3 \cdot 2$. $\eta$'nın normu 5'tir. $\hat{\eta} + \omega^3$'ün normu $6 + 3 \cdot 4 = 18$, sınır ise $4 \cdot 6 = 24$'tür.
4. Denetimli olması, (b) olgusuyla, $\hat{\eta} + \omega^k$'nin normu için $M_i$ sınırını verir. Daha küçük olması (a) olgusunu verir.
:::

::: answer chk:ptot-classification

1. 1 numaralı öncülü. $z < 1$ parçası $z = 0$ için doğru, $z = 1$ için yanlıştır ve $1 < 3$'tür.
2. $n$ sayısı bir terslenmeyle girer ve bir terslenme, bir adın ordinalini değiştirmez. Adın kodunu değiştirir, bu yüzden $n$ sınıra $m(n)$ sayısıyla girer.
3. Bu, verilenlerden belli olmaz. Teorem gereğince $\mathsf{PA}$, $f$ için *en az bir* programın tam olduğunu ispatlar. @prop:ptot-other-program gereğince $f$ için bazı programların ispatı yoktur ve bunların da bir zaman sınırı olabilir.
4. Hayır. Öyle olsaydı $f$ için en az bir programın bir $F_\alpha(n + 1)$ zaman sınırı olurdu ve $F_{\varepsilon_0}$ bu fonksiyona baskındır.
:::

::: answer chk:ptot-reflection

1. Kümeler teorisi, $\mathsf{PA}$'nın aksiyomlarının $\mathbb{N}$ içinde doğru olduğunu ve kuralların doğru cümlelerden doğru cümlelere götürdüğünü ispatlar. Demek ki her teorem doğrudur. $\exists s \, \mathrm{Run}(e, x, s)$ bir teoremse böyle bir çalışma vardır.
2. Öyle $e$ ve $x$ vardır ki $e$, $x$'te durmadığı hâlde $T$ onun $x$'te durduğunu ispatlar. Bu, yanlış bir teoremdir. @ex:ptot-bad-reflection içinde görüldüğü gibi $T$ tutarsız olmayabilir.
3. Beş. $n$ için $n + 2$ tur vardır ve her biri bir sıçrama kullanır.
4. $\operatorname{next}$ fonksiyonu, bütün küçük formüllerin doğruluğu için ilkel özyinelemeli bir test gerektirir. Ortak bir $\theta$ formülüyle $e$ ve $x$ kodları yalnızca onun içinde duran sayılardır ve $f$, bütün programlar ve bütün ispatlar için aynı fonksiyon sembolüdür.
:::

::: answer chk:ptot-computing

1. Yalnızca yürüyüşün 5000'den fazla adımı olduğunu. Değer, 2 ile ardıl adımlarının sayısının toplamıdır ve cevap, adımların kaçının bu türden olduğunu söylemez. `Fast` kesin değeri bulur, çünkü $F_2$'nin formülünü kullanır.
2. Bir adım, kodun yalnızca son terimini değiştirir. Demek ki her adımda en çok bir terim gider.
3. $\omega \cdot 2 + 1$'dir. Bir $\omega$ teriminin normu 2, bir 1 teriminin normu 1'dir ve iki $\omega$ terimi bir işaret için daha yer bırakır.
4. Döngünün, kendisinden önceden okunabilecek bir sınırı yoktur. Yolun vardır: uzunluğunu adın ordinali ve kodların büyümesi sınırlar. Bu, yalnızca bir sayının yarısı için değil, bu biçimdeki her teorem için işler.
:::

## Alıştırmalar

::: solution exr:ptot-f-two-six
$F_1(n) = 2n + 1$'dir ve onu yedi kez uygularız: $6 \to 13 \to 27 \to 55 \to 111 \to 223 \to 447 \to 895$. Demek ki $F_2(6) = 895$. Sonra, $F_{\omega + 1}(0) = F_\omega(0) = F_1(0) = 1$ ve $F_\omega(1) = F_2(1) = 7$.
:::

::: solution exr:ptot-formulas
$F_1(n) = F_0^{(n + 1)}(n)$, $n + 1$ kez 1 ekler, demek ki $2n + 1$'dir. $F_1^{(k)}$'nin formülü $k = 0$ için doğrudur. $k$ için geçerliyse
$$ F_1^{(k + 1)}(n) = 2 \bigl( 2^k (n + 1) - 1 \bigr) + 1 = 2^{k + 1}(n + 1) - 1 . $$
$k = n + 1$ için bu, $F_2(n) = 2^{n + 1}(n + 1) - 1$'dir.
:::

::: solution exr:ptot-hardy-small
İki limit adımı vardır. İlki $(\omega \cdot 2, 3)$'ten $(\omega + 4, 3)$'e gider. Dört ardıl adımı $(\omega, 7)$'ye götürür. İkinci limit adımı $(8, 7)$'ye gider ve sekiz ardıl adımı $(0, 15)$'e götürür. Demek ki değer 15'tir. Yürüyüşün 14 adımı vardır ve bunların 12'si ardıl adımıdır.
:::

::: solution exr:ptot-self-power
Cevap $\alpha = 3$'tür.

Birincisi, bütün $n \ge 4$ için $s(n) > F_2(n)$'dir. $n = 4$ için $256 > 159$. $n \ge 4$ için $s(n + 1) \ge (n + 1) \, n^n \ge 5 s(n)$ ve $F_2(n + 1) + 1 = 2 \cdot \frac{n + 2}{n + 1} (F_2(n) + 1) \le 2.4 \, (F_2(n) + 1)$. Demek ki $s(n) \ge F_2(n) + 1$ eşitsizliği $n$'den $n + 1$'e geçer. Dolayısıyla $F_2$, $s$'ye baskın değildir; $F_0$ ve $F_1$ de değildir. $n \le 3$ için $s$'nin değerleri 1, 1, 4, 27, $F_2$'ninkiler 1, 7, 23, 63'tür. Demek ki $s(n) > F_2(n)$ ancak ve ancak $n \ge 4$ ise geçerlidir.

İkincisi, bütün $n \ge 1$ için $F_3(n) > s(n)$'dir. $F_3(n) \ge F_2(F_2(n)) > 2^{F_2(n)}$ ve $F_2(n) \ge n^2$'dir, bu yüzden $2^n \ge n$ olduğundan $F_3(n) > 2^{n^2} \ge n^n$ olur. $n = 0$ için iki fonksiyonun da değeri 1'dir.
:::

::: solution exr:ptot-tower

1. $n = 0$ için iki taraf da 1'dir ve istisna budur. $n \ge 1$ olsun. $j \ge 1$ için $F_2^{(j)}(n) \ge t(j)$ olduğunu $j$ üzerinde tümevarımla gösteririz. $j = 1$ için bu, $F_2(n) \ge 2$ der. Adım için $F_2(y) \ge 2^{y + 1} - 1 \ge 2^y$ kullanırız:
$$ F_2^{(j + 1)}(n) \ge 2^{F_2^{(j)}(n)} \ge 2^{t(j)} = t(j + 1) . $$

   $j = n + 1$ ile $F_3(n) \ge t(n + 1) > t(n)$ elde ederiz.

2. $n = 4$ için $t(4) = 65\,536 > 159 = F_2(4)$. $n \ge 4$ olmak üzere $t(n) \ge F_2(n) + 1 = 2^{n + 1}(n + 1)$ olduğunu varsayalım. Bu sayı en az $2n + 4$'tür. Demek ki
$$ t(n + 1) = 2^{t(n)} \ge 2^{2n + 4} = 2^{n + 2} \cdot 2^{n + 2} \ge 2^{n + 2} (n + 2) = F_2(n + 1) + 1 . $$
:::

::: solution exr:ptot-composition

1. $e_g$ ve $e_f$, $g$ ve $f$ için ispatlanabilir biçimde tam programlar olsun. $R(x, s)$, $s$'nin, $\mathrm{Run}(\bar{e}_g, x, s_1)$ ve $\mathrm{Run}(\bar{e}_f, U(s_1), s_2)$ olan bir $(s_1, s_2)$ ikilisinin kodu olduğunu söylesin ve $u(x, s) = U(s_2)$ olsun. $T$, her $x$ için $s_1$'in var olduğunu, sonra da $U(s_1)$ girdisi için $s_2$'nin var olduğunu ispatlar. Demek ki $T \vdash \forall x \, \exists s \, R(x, s)$ ve @lem:ptot-search lemmasının programı ispatlanabilir biçimde tamdır. Bu program $f(g(x))$'i hesaplar.
2. $e$, $f$ için ispatlanabilir biçimde tam bir program olsun. $R(n, s)$, $s$'nin şöyle bir $s_0, \dots, s_{n - 1}$ dizisini kodladığını söylesin: $s_0$, $e$'nin 1 girdisi üzerindeki bir çalışmasıdır ve her $s_{i + 1}$, $e$'nin $U(s_i)$ girdisi üzerindeki bir çalışmasıdır. $\mathsf{PA}$, $n$ üzerinde tümevarımla $\exists s \, R(n, s)$'yi ispatlar: $n = 0$ için boş dizi iş görür ve $\mathrm{Tot}(\bar{e})$ bir çalışma daha verir. Tümevarım, $\exists s \, R(n, s)$ $\Sigma_1$ formülü içindir. Program $s$'yi arar ve $U(s_{n - 1})$'i, $n = 0$ ise 1'i yazdırır.
:::

::: solution exr:ptot-two-programs
Program, @eq:ptot-hardy-step kuralıyla $(\omega^{e_x}, x)$'ten kod 0 olana kadar yürüsün, sonra $x^2$'yi yazdırsın. Bu, $R(x, i) \colon \operatorname{cd}(\hat{\omega}^{e_x}, x, i) = 0$ ve $u(x, i) = x^2$ için arama programıdır. Her yürüyüş biter, demek ki program $q$'yu hesaplar. $\mathsf{PA}$'nın onun tam olduğunu ispatladığını varsayalım. @lem:ptot-search gereğince o zaman $\forall x \, \exists i \, R(x, i)$'yi ispatlar. Bu $R$ ile ve $u = \operatorname{nb}$ ile lemma, $F_{\varepsilon_0}$ için ispatlanabilir biçimde tam bir program verir. Bu, @cor:ptot-epsilon ile çelişir.
:::

::: solution exr:ptot-n-iterations

1. $G_1(n) = 2n$ ve $G_2(n) = 2^n n$. $G_3(0) = 0$, $G_3(1) = G_2(1) = 2$ ve $G_3(2) = G_2(G_2(2)) = G_2(8) = 2048$. $G_0$ ve $F_0$ aynı fonksiyondur. $G_1$'in değerleri 0, 2, 4, $F_1$'inkiler 1, 3, 5'tir. $G_2$'ninkiler 0, 2, 8, $F_2$'ninkiler 1, 7, 23'tür. Demek ki $k = 1$ ve $k = 2$ için bütün $n \le 2$ değerlerinde farklıdırlar.
2. $S(n) = n + 1$ olsun. İddia $G_k \circ S = S \circ F_k$'dir ve $k = 0$ için açıktır. $k$ için geçerliyse her $r$ için $G_k^{(r)} \circ S = S \circ F_k^{(r)}$ olur: $S$'yi sağdan sola, $G_k$'lerin birbiri ardına içinden geçirin. $r = n + 1$ ile
$$ G_{k + 1}(n + 1) = G_k^{(n + 1)}(n + 1) = F_k^{(n + 1)}(n) + 1 = F_{k + 1}(n) + 1 . $$

   Demek ki $F_3(1) = G_3(2) - 1 = 2047$.

3. $G_\omega(n + 1) = F_\omega(n) + 1 = F_{n + 1}(n) + 1 = G_{n + 1}(n + 1)$ olmasını isteriz. Demek ki $G$ fonksiyonları için $\omega[n] = n$ alınır.
:::

::: solution exr:ptot-other-omega

1. @thm:ptot-domination teoreminin 2. maddesi gereğince $F_{h(n)}(n) < F_{h(n)}(n + 1)$. @eq:ptot-succ-step gereğince bütün $k$ için $F_k(m) \le F_{k + 1}(m)$ olur ve bu yüzden $F_{h(n)}(n + 1) \le F_{h(n + 1)}(n + 1)$.
2. $n \ge 1$ için $F_0(n) < F_1(n) < F_2(n) < \dots$ sayıları kesin artar, bu yüzden $f(n)$'yi geçerler. $h(0) = 0$ olsun ve $h(n)$, $h(n - 1)$'den büyük olup $F_{h(n)}(n) > f(n)$'yi sağlayan en küçük sayı olsun. $n = 0$'da, $h$ ne olursa olsun, $F^h$'nin değeri 1'dir.
3. $F_{\varepsilon_0}$ hesaplanabilirdir, bu yüzden $h(n)$'nin aranması bir programdır ve durur. Ama $h$, $\mathsf{PA}$ içinde ispatlanabilir biçimde tam değildir, çünkü öyle olsaydı $n \mapsto F_{h(n)}(n)$ de ispatlanabilir biçimde tam olurdu. Oysa bu fonksiyon $n \ge 1$ için $F_{\varepsilon_0}(n)$'den büyüktür ve @cor:ptot-epsilon sonucunun 1. ve 2. maddeleri gereğince ispatlanabilir biçimde tam hiçbir fonksiyon böyle değildir. Demek ki hesaplanabilir bir temel diziyle $F_\omega$, bizim dizilerimizle tanımlanan $F_{\varepsilon_0}$'dan büyük olabilir. Böyle bir cümlenin yalnızca temel diziler belirtilirse bir anlamı vardır.
:::

::: solution exr:ptot-hardy-increasing

1. $\alpha$ bir limit olsun ve 1. ve 2. maddeler daha küçük bütün kodlar ve bütün $n$ için geçerli olsun. $\alpha[n]$ için 1. madde gereğince $H_\alpha(n) = H_{\alpha[n]}(n) \ge n$. Sonra,
$$ H_\alpha(n) = H_{\alpha[n]}(n) < H_{\alpha[n]}(n + 1) \le H_{\alpha[n + 1]}(n + 1) = H_\alpha(n + 1) . $$

   İlk eşitsizlik, $\alpha[n]$ için 1. maddedir. İkincisi, @lem:ptot-walks lemmasının 2. maddesiyle, $\alpha[n + 1]$ ve $n + 1$ sayısı için 2. maddedir. $\alpha \to_n \beta$ ve $\beta \ne \alpha$ ise $\alpha[n] \to_n \beta$ olur ve $\alpha[n]$ için 2. madde $H_\beta(n) \le H_{\alpha[n]}(n) = H_\alpha(n)$ verir.

2. $H_5(n) = n + 5$ ve $H_\omega(n) = 2n + 1$. Demek ki $H_5(n) \le H_\omega(n)$ ancak ve ancak $n \ge 4$ ise, kesin eşitsizlik de ancak ve ancak $n \ge 5$ ise geçerlidir. 5'in normu 5'tir, bu yüzden lemma eşitsizliği $n = 5$'ten başlayarak verir. İki değerin de 9 olduğu $n = 4$ durumunu kaçırır.
:::

::: solution exr:ptot-walk-omega-two
Her zaman bütçenin izin verdiği en büyük kodu alırız.

1. İlk elemanın normu en çok $n + 1$'dir, demek ki $\omega + (n - 1)$'dir. Oradan $\omega$'ya kadarki elemanlar $n$ koddur. $n + 1$ numaralı elemanın normu $2n + 1$ olabilir, demek ki bu eleman $2n + 1$ sayısıdır. Oradan 0'a kadar $2n + 2$ eleman vardır. Toplam $3n + 2$'dir.
2. İlk eleman $\omega \cdot 2 + (n - 3)$'tür ve oradan $\omega \cdot 2$'ye kadarki elemanlar $n - 2$ koddur. Bütçe şimdi $n' = 2n - 2$'dedir. 1. madde gereğince $3 n' + 2 = 6n - 4$ eleman daha vardır. Toplam $7n - 6$'dır.
3. İlk elemanın normu en çok 6'dır, demek ki $\omega \cdot 3$'tür. Bütçe şimdi 6'dadır ve 2. madde $7 \cdot 6 - 6 = 36$ eleman daha verir. Demek ki uzunluk, @sec:ptot-controlled kısmındaki tabloda olduğu gibi 37'dir.
:::

::: solution exr:ptot-slow-function

1. $F_{\varepsilon_0}(0) = 1$, demek ki $f(0) = 0$ ve $f(1) = 1$. $1 \le x < F_{\varepsilon_0}(1)$ için, yani $F_{\omega^\omega}(1) - 1$ sayı için $f(x) = 1$'dir. $x$, $F_{\varepsilon_0}(0), \dots, F_{\varepsilon_0}(y)$ sayılarının en büyüğü olsun. O zaman $f(x)$, $y$'den büyüktür, demek ki $f$ sınırlı değildir.
2. $\mathsf{PA}$'nın programın tam olduğunu ispatladığını varsayalım. $\mathsf{PA}$ içinde çalışır ve $m$ üzerinde tümevarımla bütün $j < m$ için $F_{\varepsilon_0}(j)$ değerlerinin var olduğunu gösteririz. Bu bir $\Sigma_1$ formülüdür ve $m = 0$ için gösterilecek bir şey yoktur. Adım için $x$, bu değerlerin en büyüğü, $m = 0$ ise 0 olsun. Program $x$'te durur. Değerleri, biri $x$'ten büyük olana kadar sonuna kadar hesaplamıştır. İlk $m$ değer en çok $x$'tir, demek ki çalışma $F_{\varepsilon_0}(m)$ değerini içerir. Demek ki $\mathsf{PA}$ bütün $m$ için $F_{\varepsilon_0}(m)$'nin var olduğunu ispatlar ve bu, @cor:ptot-epsilon ile çelişir.
:::

::: solution exr:ptot-controlled-code
Normu en çok 5 olan 37 kod vardır. `examples/F13/fastgrowing` testi aşağıdaki uzunlukları hesaplar. “$\omega + 2$ ile $\omega^2$ arası” gibi bir yazım, bu normdaki kodlardan, iki uç dâhil, ikisinin arasında olanların hepsi anlamına gelir.

| $n$ | Başlangıç | Uzunluk |
| --- | --- | --- |
| 0 | $0$; $1$; öbür bütün kodlar | 0; 1; 2 |
| 1 | $k \le 2$ olan $k$; $3$ ile $\omega$ arası; öbür bütün kodlar | $k$; 3; 5 |
| 2 | $k \le 3$ olan $k$; $4$ ile $\omega$ arası; $\omega + 1$ | $k$; 4; 6 |
| 2 | $\omega + 2$ ile $\omega^2$ arası; $\omega^2 + 1$ ile $\omega^\omega$ arası; öbür bütün kodlar | 8; 16; 184 |
| 3 | $k \le 4$ olan $k$; $5$ ile $\omega$ arası; $\omega + 1$; $\omega + 2$ | $k$; 5; 7; 9 |
| 3 | $\omega + 3$ ve $\omega \cdot 2$; $\omega \cdot 2 + 1$ ve $\omega^2$; $\omega^2 + 1$ | 11; 15; 23 |
| 3 | $\omega^2 + 2$ ile $\omega^3$ arası; $\omega^3 + 1$ ile $\omega^\omega$ arası; öbür bütün kodlar | 39; 183; 5000'in üstünde |

Demek ki 3, 5, 9 ve 13 farklı uzunluk vardır, $n = 3$ için ayrıca “5000'in üstünde” cevabı da vardır. $n = 0$ için ilk elemanın normu en çok 1'dir. Bu yüzden 1'den büyük bir koddan başlayınca en iyi ilk eleman 1'dir, sonra geriye yalnızca 0 kalır. Demek ki 1'den büyük her başlangıç için uzunluk 2'dir.
:::

::: solution exr:ptot-lean-values
Aşağıdaki dosya Lean 4 ve Mathlib ile kontrol edildi. İçinde `sorry` yoktur ve yalnızca Lean'in standart aksiyomlarını kullanır. `G_succ`'un ispatı, @exr:ptot-n-iterations alıştırmasının çözümündeki, $S$ fonksiyonuyla yapılan argümandır.

```lean
import Mathlib.Logic.Function.Iterate
import Mathlib.Tactic.Linarith

/-- `F k n`: the fast-growing functions with a finite index and `n + 1` repetitions. -/
def F : ℕ → ℕ → ℕ
  | 0, n => n + 1
  | k + 1, n => (F k)^[n + 1] n

/-- The same with `n` repetitions. -/
def G : ℕ → ℕ → ℕ
  | 0, n => n + 1
  | k + 1, n => (G k)^[n] n

theorem F_zero_iterate (k n : ℕ) : (F 0)^[k] n = n + k := by
  induction k with
  | zero => rfl
  | succ k ih => rw [Function.iterate_succ_apply', ih]; rfl

theorem F_one (n : ℕ) : F 1 n = 2 * n + 1 := by
  change (F 0)^[n + 1] n = _
  rw [F_zero_iterate]; omega

theorem F_one_iterate (k n : ℕ) : (F 1)^[k] n + 1 = 2 ^ k * (n + 1) := by
  induction k with
  | zero => simp
  | succ k ih => rw [Function.iterate_succ_apply', F_one, pow_succ]; linarith

theorem F_two (n : ℕ) : F 2 n + 1 = 2 ^ (n + 1) * (n + 1) := F_one_iterate (n + 1) n

example : F 2 5 = 383 := by decide +kernel
example : F 3 1 = 2047 := by decide +kernel

theorem G_succ (k n : ℕ) : G k (n + 1) = F k n + 1 := by
  induction k generalizing n with
  | zero => rfl
  | succ k ih =>
    have h : Function.Semiconj (· + 1) (F k) (G k) := fun n => (ih n).symm
    exact ((h.iterate_right (n + 1)).eq n).symm
```
:::

::: solution exr:ptot-inverse

1. Bir ardıl adımı $a$'dan 1 çıkarır ve $v(a') = v(a) - 1$ olur. Bir limit adımı son terimi değiştirir ve kod üzerinde tümevarım kullanırız. Bir $\omega^{\eta + 1}$ terimi $\omega^\eta \cdot (m + 1)$ olur. $c^{v(\eta) + 1}$ sayısı $c^{v(\eta)} (m + 1)$ olur ve $m + 1 < c$ olduğundan bu daha küçüktür. $\delta$ limit olmak üzere bir $\omega^\delta$ terimi $\omega^{\delta[m]}$ olur. Tümevarım hipotezi gereğince $v(\delta[m]) < v(\delta)$ olur ve $c \ge 2$ olduğundan $c^{v(\delta[m])} < c^{v(\delta)}$ bulunur.
2. $c = x + 2$ ve bu $c$ ile $V = v(\omega^{e_y})$ olsun. $(\omega^{e_y}, y)$'den $V$ adım gidin ve $m$ sondaki sayı olsun. O zaman $F_{\varepsilon_0}(y) > x$ ancak ve ancak $m > x$ ise geçerlidir. $m > x$ ise bu açıktır, çünkü sayı hiç düşmez. $m \le x$ olsun. O zaman yoldaki bütün sayılar en çok $x$'tir, bu yüzden 1. madde her adıma uygulanır. $v$ sayısı en çok $V$ kez düşebilir, bu yüzden $V$ adım sonra kod 0'dır ve değer $m$'dir. $v$ fonksiyonu ve $V$ adım sonraki durum, $x$ ve $y$'ye ilkel özyinelemeli olarak bağlıdır.
3. $F_{\varepsilon_0}(x) > x$ olduğundan $f(x)$, $F_{\varepsilon_0}(y) > x$ olan en küçük $y \le x$'tir. Bu, ilkel özyinelemeli bir testle yapılan sınırlı bir aramadır. Demek ki $f$ ilkel özyinelemelidir ve $\mathsf{PRA}$ içinde bile ispatlanabilir biçimde tamdır. Bu, @exr:ptot-slow-function ile çelişmez. Orada $\mathsf{PA}$'nın $f$ için özel bir programa güvenmediğini gördük. O program gereğinden çok daha büyük sayılar hesaplar.
:::

::: solution exr:ptot-each-value

1. $(\omega^{e_n}, n)$'den 0 koduna yürüyüş sonlu bir hesaplamadır ve $\mathsf{PA}$ onu satır satır kontrol edebilir. @thm:ptot-hardy teoreminin 3. maddesi gereğince $F_{\varepsilon_0}(n) - n$ ardıl adımı vardır. Başta bir limit adımı da vardır. Demek ki $F_{\varepsilon_0}(n) - n$'den fazla satır vardır.
2. @eq:ptot-proof-writer içindeki $\pi(n)$ ispatı böyle bir ispattır. Yürüyüşü izlemez; $n + 2$ sıçramayla $e_{n + 2}$'ye kadar sonlu ötesi tümevarımı ispatlar. $\pi(n)$'nin kodu $n$'nin ilkel özyinelemeli bir fonksiyonudur, uzunluğu da öyledir.
3. $\mathsf{PA}$ bütün $n$ için $\pi(n)$'nin, $n$ için olan cümlenin bir ispatı olduğunu ispatlar. $n$ için olan cümlenin doğru olduğu sonucuna varmak için “$\mathsf{PA}$ onu ispatlar”dan “o geçerlidir”e geçiş adımı gerekir. Bu, bu program için yansıma ilkesidir. @cor:ptot-epsilon gereğince $\mathsf{PA}$'da bu adım yoktur.
:::

::: solution exr:ptot-pi-one

1. $\mathsf{PA}$'nın ispatlanabilir biçimde tam her fonksiyonu $T$'nin de ispatlanabilir biçimde tam bir fonksiyonudur. Şimdi, $e$ $f$'yi hesaplamak üzere, $T \vdash \mathrm{Tot}(\bar{e})$ olsun. O zaman $\mathsf{PA}$, $\forall z \, C(z) \rightarrow \mathrm{Tot}(\bar{e})$'yi ispatlar ve bu yüzden
$$ \mathsf{PA} \vdash \forall x \, \exists s \, \bigl( \mathrm{Run}(\bar{e}, x, s) \vee \neg C(s) \bigr) . $$

   Parantez içindeki formül için arama programını alın. $s$, $e$'nin $x$ üzerindeki bir çalışmasıysa $U(s)$'yi, değilse 0'ı yazdırır. @lem:ptot-search gereğince $\mathsf{PA}$ içinde ispatlanabilir biçimde tamdır. $B$ doğru olduğundan $\neg C(s)$ hiçbir $s$ için geçerli değildir. Demek ki program $f$'yi hesaplar.

2. Hayır. $\mathrm{Con}_{\mathsf{PA}}$ cümlesi doğrudur ve $B$'nin biçimindedir. 1. madde ve @cor:ptot-epsilon gereğince $F_{\varepsilon_0}$ fonksiyonu orada ispatlanabilir biçimde tam değildir.
3. @ex:ptot-three-programs içindeki C programı.
4. 1\. maddenin sonunda. Bir $z$ için $C(z)$ yanlışsa yeni program, $f$'nin başka bir değer aldığı yerde 0 yazdırabilir. @ex:ptot-unsound yanlış bir aksiyomun ne yaptığını gösterir.
:::

::: solution exr:ptot-one-program

1. $e$, $x$'te duruyorsa çalışmanın kodu bir $s$ sayısıdır ve $\mathsf{PRA}$, bunun bir çalışmanın kodu olduğunu bir hesaplamayla ispatlar. Demek ki $\mathsf{PA}$, $A$'yı ve onunla birlikte $A$ ile biten her koşullu önermeyi ispatlar. Öbür yön için $\mathsf{PA}$'nın $\Box_{\mathsf{PA}} A \rightarrow A$'yı ispatladığını varsayalım. Löb teoremi gereğince $\mathsf{PA}$, $A$'yı ispatlar. (F5'te ispatlanabilirlik için başka bir formül vardır. Ama oradaki ispat yalnızca köşegen lemmasını ve üç türetilebilirlik koşulunu gerektirir. $\Box_{\mathsf{PA}}$ için bunları @lem:hilp-diagonal ve @cor:hilp-derivability verir.) $\mathsf{PA}$'nın teoremleri doğrudur, demek ki $e$, $x$'te durur.
2. Sonsuza kadar çalışan bir program ve 0 girdisini alın. 1. madde gereğince $\mathsf{PA}$ bu program için koşullu önermeyi ispatlamaz. Ama koşullu önerme $\mathrm{Rfn}_{\mathsf{PA}}$'dan çıkar. Demek ki $\mathsf{PA}$, $\mathrm{Rfn}_{\mathsf{PA}}$'yı ispatlamaz. Burada ikinci eksiklik teoreminin yerini Löb teoremi alır.
:::

::: solution exr:ptot-totality-consistency

1. $\lambda = \gamma + \omega^\delta$ olsun. Sabit bir $p$ sayısıyla yapılan bir yürüyüş her zaman biter. $\mathsf{PA}$ bunu, $c = p + 2$ ile @exr:ptot-inverse alıştırmasındaki $v$ sayısından bilir. Kod üzerinde tümevarım kullanırız. $\delta = \eta + 1$ ise $\lambda[m]$, $\lambda[k]$'ye $m - k$ tane daha $\omega^\eta$ terimi eklenmiş hâlidir. Yürüyüş bunları birbiri ardına kaldırır. $\delta$ bir limitse tümevarım hipotezi gereğince $\delta[m] \to_p \delta[k]$ olur ve @lem:ptot-walks lemmasının 1. maddesi iddiayı verir.
2. Tümevarım, içinde bütün $a, b, k, m$'nin bulunduğu cümle içindir. $a = 0$ için iddia açıktır. $a \ne 0$ olmak üzere, $(a, m)$'den başlayan yürüyüş en çok $i + 1$ adım gerektirsin.

   - $a = c + 1$ olsun. $(c, m + 1)$'den başlayan yürüyüş en çok $i$ adımda biter. $b = a$ ise $(b, k)$'den ilk adım $(c, k + 1)$'e götürür ve tümevarım hipotezi $k + 1 \le m + 1$ ve $c \to_{k + 1} c$ ile uygulanır. $b \ne a$ ise $c \to_k b$ olur ve hipotez $k \le m + 1$ ile uygulanır.
   - $a$ bir limit olsun. $(a[m], m)$'den başlayan yürüyüş en çok $i$ adımda biter. 1. madde gereğince $a[m] \to_k a[k]$. $b = a$ ise $(b, k)$'den ilk adım $(a[k], k)$'ye götürür ve tümevarım hipotezi $a[k]$'ye uygulanır. $b \ne a$ ise $a[k] \to_k b$, demek ki $a[m] \to_k b$ olur ve hipotez $b$'ye uygulanır.

3. $a$ ve $m$ verilsin. $a \prec \hat{\omega}^{e_n}$, $N(a) \le n$ ve $m \le n$ olan bir $n$ alın. $T$'nin aksiyomu gereğince $(\hat{\omega}^{e_n}, n)$'den başlayan yürüyüş biter. @lem:ptot-walks lemmasının 3. maddesi gereğince $\hat{\omega}^{e_n} \to_n a$. Demek ki 2. madde gereğince $(a, n)$'den başlayan yürüyüş biter. 2. maddeyi $b = a$ ile bir kez daha kullanırız ve $(a, m)$'den başlayan yürüyüş de biter. Bu, $D(a)$'dır. İspatta $a$ bir değişkendir.
4. 3\. madde gereğince bütün $H_a(m)$ değerleri vardır, bu yüzden $T$ onlardan söz edebilir. (a) ve (b) olguları, kodlar hakkında, $\mathsf{PA}$'nın sayı olarak kodlar üzerinde tümevarımla ispatladığı ifadelerdir. Toplam yasası @lem:ptot-graph lemmasının 3. maddesidir ve @lem:ptot-hardy-monotone lemmasının yerini bu alıştırmanın 2. maddesi alır. Sonra $i$ üzerinde tümevarımla, @eq:ptot-pay içindeki gibi, $M_i$'nin var olduğu ve $H_{\hat{\alpha}_i}(M_i) \le H_{\hat{\alpha}}(q(n))$ olduğu gösterilir. $M_i > i$ olduğundan uzunluk en çok $H_{\hat{\alpha}}(q(n))$'dir.
5. $p$, $e$'nin $x$'te durduğunun $\mathsf{PA}$ içinde bir ispatı, $h_0$ da ona ait ad olsun. @lem:ptot-false-path lemmasının 3. maddesi gereğince $o(h_1), o(h_2), \dots$ ordinalleri, sabit bir $g$ ve $h_0$'ın kodu için denetimlidir. 4. madde gereğince yolun bir sonu vardır, demek ki doğru bir $\theta(e, x, k)$ vardır ve $e$, $x$'te durur. $o(h_0)$ ordinali $p$'ye bağlıdır ve $\varepsilon_0$'dan küçük herhangi bir kod olabilir. Bütün $a$ için $D(a)$'ya bir cümlede ihtiyaç duymamızın nedeni budur. Demek ki $T$, $\mathrm{Rfn}_{\mathsf{PA}}$'yı ispatlar ve @prop:ptot-beyond-consistency gereğince $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar.
:::
