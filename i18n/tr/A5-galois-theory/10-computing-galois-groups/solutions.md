---
title: Çözümler
source: content/A5-galois-theory/10-computing-galois-groups/solutions.md
source_hash: "e39f1496"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cgal-discriminant
1. Burada $p = -4$ ve $q = 1$, bu yüzden $\Delta = -4(-4)^3 - 27 = 256 - 27 = 229$. Değer pozitif olduğu için kübik polinomun üç gerçek kökü vardır.
2. Köklerden $\delta = i - (-i) = 2i$ ve $\Delta = \delta^2 = -4$ bulunur. Formülden $b^2 - 4ac = 0 - 4 = -4$ bulunur.
3. Burada $n = 4$, bu yüzden işaret $(-1)^6 = 1$ ve $a = 1$. Köklerin çarpımı $d = -2$'dir, bu yüzden $\prod f'(\alpha_i) = 4^4(-2)^3 = -2048$. Bu negatiftir, yani $\mathbb{Q}$'da bir kare değildir ve @thm:cgal-discriminant-square gereğince $\operatorname{Gal}(f)$, $A_4$'ün içinde yer almaz.
:::

::: answer chk:cgal-cubics
1. Olası rasyonel kökler yalnızca $\pm 1$'dir ve $f(1) = -3$, $f(-1) = 1$. Bu yüzden kübik polinom indirgenemezdir. Diskriminantı $-4(-3)^3 - 27 = 81 = 9^2$'dir, bu yüzden grup @thm:cgal-cubic gereğince $A_3$'tür.
2. Kübik polinom $K = \mathbb{Q}(\sqrt{-3})$ üzerinde de indirgenemez kalır: $K$'deki bir kök, $\mathbb{Q}$ üzerinde en çok 2. dereceden olurdu, oysa $\sqrt[3]{2}$'nin derecesi 3'tür. Diskriminantı $-108 = (6\sqrt{-3})^2$, $K$'de bir karedir. Bu yüzden $K$ üzerindeki grup $A_3$'tür.
3. Hayır. $A_3$ grubu için $\Delta$'nın $\mathbb{Q}$'da bir kare olması gerekir ve rasyonel sayıların kareleri negatif olmaz.
:::

::: answer chk:cgal-quartics
1. Burada $a = c = 0$, $b = 4$ ve $d = 2$, bu yüzden @thm:cgal-quartic gereğince $R = x^3 - 4x^2 - 8x + 32 = (x - 4)(x^2 - 8)$ ve $\Delta = \Delta(R) = (4 - 2\sqrt2)^2(4 + 2\sqrt2)^2(4\sqrt2)^2 = 64 \cdot 32 = 2048$. Dördüncü dereceden polinom, 2 için Eisenstein ölçütüyle indirgenemezdir. $R$ kübiğinin tek bir rasyonel kökü vardır: $t = 4$. O zaman $t^2 - 4d = 8$ ve $8 \cdot 2048 = 128^2$, ayrıca $a^2 - 4(b - t) = 0$ olur. İkisi de iyidir, bu yüzden @prop:cgal-c4-d4 gereğince $G = C_4$.
2. Kökler $\pm\beta, \pm\gamma$ olup $\beta^2 + \gamma^2 = -b$. $\beta$'yı $-\beta$ ile eşleştirince $\theta = -\beta^2 - \gamma^2 = b$ bulunur ve bu, $R$'nin $K$'deki bir köküdür. Yani $R$'nin $K$'de bir kökü vardır ve @thm:cgal-quartic, $G$'yi $V_4$ içine ya da $D_4$'ün bir eşleniğinin içine yerleştirir.
3. Eşleniklik farkıyla beş geçişli alt grup şunlardır: $S_4$, $A_4$, $D_4$, $C_4$ ve $V_4$. Bir 4-devir tek permütasyondur, bu yüzden $D_4$ ve $C_4$, $A_4$'ün içinde değildir. $A_4$'ün içinde olanlar $A_4$ ve $V_4$'tür.
:::

::: answer chk:cgal-reduction
1. 11 modülünde $x^3 - 2 = (x + 4)(x^2 - 4x + 5)$ olur ve ikinci dereceden çarpan indirgenemezdir. Örüntü $1\,2$'dir ve Frobenius permütasyonu bir transpozisyondur. 13 modülünde 2 bir küp olmadığı için kübik polinom indirgenemezdir. Örüntü $3$'tür ve Frobenius permütasyonu bir 3-devirdir. İkisi de $x^3 - 2$'nin grubu olan $S_3$'ün içindedir.
2. $p \geq 5$ olan bir asal $\Delta$'yı bölmez. @thm:cgal-dedekind gereğince örüntü, $V_4$'ün bir elemanının devir tipidir, yani $1\,1\,1\,1$ ya da $2\,2$'dir. İkisi de $4$ örüntüsü değildir, bu yüzden $f$, $p$ modülünde indirgenebilirdir.
3. $C_4$ grubu birim elemandan, iki tane 4-devirden ve iki transpozisyonun bir çarpımından oluşur. Bu yüzden örüntüler $1\,1\,1\,1$, $4$ ve $2\,2$'dir. $1\,1\,2$ ve $1\,3$ örüntüleri hiçbir zaman görülmez.
:::

::: answer chk:cgal-chebotarev
1. $x^4 + 1$'in grubu $V_4$'tür, bu yüzden @cor:cgal-frobenius-density gereğince yoğunluk $1/4$'tür. Bu polinom, tek sayı olan bir $p$ asalı modülünde ancak ve ancak $\mathbb{F}_p$, $x^4 + 1$'in bir kökünü, yani 8. dereceden ilkel bir birim kökü içeriyorsa parçalanır. Bu, $8 \mid p - 1$ olduğunda olur; yani bu asallar $p \equiv 1 \pmod 8$ olanlardır.
2. $A_3$ grubunda birim eleman ve iki tane 3-devir vardır. Bu yüzden $1\,1\,1$ örüntüsünün yoğunluğu $1/3$, $3$ örüntüsünün yoğunluğu $2/3$'tür ve $1\,2$ örüntüsü hiçbir zaman görülmez.
3. @thm:cgal-dedekind gereğince $G$ bir 3-devir ve bir 4-devir içerir. Bu yüzden $12$, $\lvert G\rvert$'yi böler ve $G$ tek (yani çift olmayan) bir permütasyon içerir. $S_4$'ün bu özelliğe sahip tek alt grubu $S_4$'tür.
:::

::: answer chk:cgal-resolvents
1. Bir permütasyon ancak ve ancak $\{1, 2\}$ kümesini kendisine gönderiyorsa $x_1 + x_2$'yi sabit bırakır. Bu yüzden sabitleyen $\langle (12), (34) \rangle$ grubudur, mertebesi 4'tür ve $R_F$'nin derecesi $24/4 = 6$'dır. Kökleri, $\alpha_i + \alpha_j$ biçimindeki altı toplamdır.
2. Hayır. @prop:cgal-resolvent-root gereğince basit bir rasyonel kök, $G$'yi $\langle (12), (34) \rangle$ grubunun bir eşleniğinin içine yerleştirirdi. Bu grup bir indeks çiftini bir arada tutar, bu yüzden geçişli değildir. Oysa indirgenemez bir dördüncü dereceden polinomun grubu geçişlidir.
3. $k \mapsto 2k$ 4-devri $F_{20}$'dedir ve tek permütasyondur. Bu yüzden $F_{20} \not\subseteq A_5$ olur ve $F_{20} \cap A_5$ grubunun $F_{20}$ içindeki indeksi 2'dir, yani mertebesi 10'dur. Bu grup beş ötelemeyi ve $k \mapsto -k + b$ biçimindeki beş dönüşümü içerir. Bu dönüşümlerin her biri bir noktayı sabit bırakır ve iki çiftin her birinde iki noktanın yerini değiştirir, bu yüzden çift permütasyondur. Bu on dönüşüm beşgenin simetrileridir, yani $D_5$ grubudur.
:::

::: answer chk:cgal-inverse
1. Burada $A = C_5$, bu yüzden $r = 1$ ve $n_1 = 5$. $p \equiv 1 \pmod 5$ olan en küçük asal $p = 11$'dir. İspat, grubu $(\mathbb{Z}/11)^\times \cong C_{10}$ olan $\mathbb{Q}(\zeta_{11})$'i kullanır ve $E$'yi, mertebesi 2 olan alt grubunun sabit cismi olarak alır. Bu cisim, derecesi 5 olan $\mathbb{Q}(\zeta_{11} + \zeta_{11}^{-1})$'dir.
2. $p_1 = p_2 = p$ olsaydı grup, tek sayı olan bir $p$ asalı için devirli olan $(\mathbb{Z}/p)^\times$ ya da $(\mathbb{Z}/p^2)^\times$ olurdu. Devirli bir grubun bölüm grupları da devirlidir, bu yüzden $C_2 \times C_2$ bir bölüm grubu olamaz. İspat iki grubun çarpımına ihtiyaç duyar ve farklı asallar bunu @prop:rcrt-units-product ile sağlar.
3. Evet. Genel dördüncü dereceden $x^4 - t_1x^3 + t_2x^2 - t_3x + t_4$ polinomundan $t = (0, 0, 0, 1)$ noktasında gelir ve grubu $V_4$'tür. Bu bir çelişki değildir. Hilbert'in teoremi, grubun pek çok özelleştirmede $S_4$ kaldığını söyler, hepsinde kaldığını söylemez.
:::

## Alıştırmalar

::: solution exr:cgal-x3-9x-9
3 için Eisenstein ölçütüyle indirgenemezdir. Burada $p = -9$ ve $q = 9$, bu yüzden $\Delta = -4(-729) - 27 \cdot 81 = 2916 - 2187 = 729 = 27^2$. Bu yüzden grup @thm:cgal-cubic gereğince $A_3$'tür. $\Delta > 0$ olduğu için üç kök de gerçektir.
:::

::: solution exr:cgal-x3-3x-3
Burada $p = -3$ ve $q = 3$, bu yüzden $\Delta = 108 - 243 = -135 = -15 \cdot 3^2$. Kübik polinom 3 için Eisenstein ölçütüyle indirgenemezdir. Diskriminant bir kare değildir, bu yüzden $\mathbb{Q}$ üzerindeki grup $S_3$'tür. $\Delta < 0$ olduğu için tek bir gerçek kök vardır.

$K = \mathbb{Q}(\sqrt{-15})$ üzerinde kübik polinom indirgenemez kalır, çünkü $K$'deki bir kök $\mathbb{Q}$ üzerinde en çok 2. dereceden olurdu. Şimdi $\Delta = (3\sqrt{-15})^2$, $K$'de bir karedir, bu yüzden $K$ üzerindeki grup $A_3$'tür.
:::

::: solution exr:cgal-x3-2-patterns
17 modülünde kübik polinom $(x - 8)(x^2 + 8x - 4)$'tür, çünkü $8^3 = 512 = 30 \cdot 17 + 2$ ve ikinci dereceden çarpanın kökü yoktur. Örüntü $1\,2$'dir, yani bir transpozisyondur. 19 modülünde 2 bir küp olmadığı için kübik polinom indirgenemezdir, bu yüzden örüntü $3$'tür, yani bir 3-devirdir. 43 modülünde üç kökü vardır: $-9$, $-11$ ve $20$. Bu yüzden örüntü $1\,1\,1$'dir, yani birim elemandır. $S_3$'teki üç devir tipi de görülür.
:::

::: solution exr:cgal-x4-plus-3
Burada $a = b = c = 0$ ve $d = 3$. Formül $R = x^3 - 12x = x(x^2 - 12)$ verir ve tek rasyonel kökü $t = 0$'dır. Diskriminant $256 \cdot 27 = 6912 = 2^8 \cdot 3^3$'tür ve bir kare değildir. Dördüncü dereceden polinom 3 için Eisenstein ölçütüyle indirgenemezdir.

Bu yüzden @alg:cgal-quartic algoritmasının 6. adımındayız. Burada $a^2 - 4(b - t) = 0$ iyidir ama $t^2 - 4d = -12$ bir kare değildir ve $-12 \cdot 6912 < 0$ da bir kare değildir. Bu yüzden $G = D_4$.
:::

::: solution exr:cgal-x4-5x-5
5 için Eisenstein ölçütüyle indirgenemezdir. Burada $a = b = 0$, $c = d = 5$, bu yüzden $R = x^3 - 20x - 25 = (x - 5)(x^2 + 5x + 5)$. İkinci dereceden çarpanın diskriminantı 5'tir, bu yüzden $t = 5$ tek rasyonel köktür. Diskriminant $5^3 \cdot 11^2$'dir ve bir kare değildir.

Sonra $t^2 - 4d = 5$ ve $a^2 - 4(b - t) = 20$. Burada $5\Delta = (5^2 \cdot 11)^2$ ve $20\Delta = (2 \cdot 5^2 \cdot 11)^2$. İkisi de iyidir, bu yüzden @prop:cgal-c4-d4 gereğince $G = C_4$.
:::

::: solution exr:cgal-cyclic-cubic-7
$\zeta = e^{2\pi i/7}$ olsun, yani $c_k = \zeta^k + \zeta^{-k}$. Bu durumda $c_1 + c_2 + c_3 = \zeta + \dots + \zeta^6 = -1$. Ayrıca $c_1c_2 = c_1 + c_3$, $c_1c_3 = c_2 + c_3$ ve $c_2c_3 = c_1 + c_2$, bu yüzden $c_1c_2 + c_1c_3 + c_2c_3 = 2(c_1 + c_2 + c_3) = -2$. Ve $c_3^2 = c_6 + 2 = c_1 + 2$ olduğundan $c_1c_2c_3 = (c_1 + c_3)c_3 = c_2 + c_3 + (c_1 + 2) = 1$. Böylece $c_k$'ler $x^3 + x^2 - 2x - 1$'in kökleridir.

Sonra $c_1^2 - 2 = \zeta^2 + \zeta^{-2} = c_2$ ve aynı şekilde $c_2^2 - 2 = \zeta^4 + \zeta^{-4} = c_3$. Bu yüzden $\mathbb{Q}(c_1)$ üç kökü de içerir ve parçalanma cismidir. $f(1) = -1$ ve $f(-1) = 1$ olduğundan kübik polinomun rasyonel kökü yoktur, yani indirgenemezdir ve bu cismin derecesi 3'tür. Böylece grubun mertebesi 3'tür ve grup $A_3$'tür. Bu, @thm:cgal-cubic ile uyumludur, çünkü $\Delta = 49 = 7^2$ bir karedir.
:::

::: solution exr:cgal-c3-c3
$f_1f_2$'nin diskriminantı $\Delta(f_1)\Delta(f_2)\operatorname{Res}(f_1, f_2)^2 = 49 \cdot 81$'dir, çünkü $\delta$'sı $f_1$'in kök farklarının, $f_2$'nin kök farklarının ve çapraz $\alpha_i - \beta_j$ farklarının çarpımıdır. Bu yüzden 13 onu bölmez ve $f_1f_2$'nin kökleri farklıdır. $f_1f_2$'nin 13 modülündeki örüntüsü $1\,1\,1\,3$'tür. @thm:cgal-dedekind gereğince $f_1f_2$'nin grubu, $f_1$'in üç kökünü sabit bırakan ve $f_2$'nin köklerini bir 3-devirde hareket ettiren bir $\sigma$ elemanı içerir.

$L_1 = L_2$ olsaydı $\sigma$, $L_1$'i sabit bırakırdı, yani $L_2$'yi ve $f_2$'nin köklerini de sabit bırakırdı. Bu yanlıştır, bu yüzden $L_1 \neq L_2$. O zaman $L_1 \cap L_2$, $L_1$'in has bir alt cismidir ve $[L_1 : \mathbb{Q}] = 3$ asal olduğundan $L_1 \cap L_2 = \mathbb{Q}$ olur. $f_1f_2$'nin parçalanma cismi $L_1L_2$'dir. Grubu, kısıtlama ile $\operatorname{Gal}(L_1/\mathbb{Q}) \times \operatorname{Gal}(L_2/\mathbb{Q}) \cong C_3 \times C_3$'e gider ve bu dönüşüm birebirdir. $[L_1L_2 : \mathbb{Q}]$ mertebesi, kısıtlama dönüşümü birebir olduğu için 9'u böler ve $L_1L_2 \neq L_2$ olduğu için 3'ü aşar. Bu yüzden 9'dur. Böylece grup $C_3 \times C_3$'tür.
:::

::: solution exr:cgal-a4-patterns
Diskriminant $576^2 = 2^{12} \cdot 3^4$'tür, bu yüzden @thm:cgal-dedekind teoreminde $p \geq 5$ olan her asal kullanılabilir. Grup $A_4$'tür ve elemanları birim eleman, sekiz tane 3-devir ve iki transpozisyonun çarpımı olan üç elemandır. Hiçbiri 4-devir değildir, bu yüzden örüntü hiçbir zaman $4$ değildir ve $f$, $p$ modülünde indirgenebilirdir. Örüntüler $1\,1\,1\,1$, $1\,3$ ve $2\,2$'dir ve @cor:cgal-frobenius-density gereğince yoğunlukları $1/12$, $2/3$ ve $1/4$'tür.
:::

::: solution exr:cgal-guess-from-shares
Test, $\Delta$'yı bölen asallar dışarıda bırakılarak ilk 2000 asal üzerinde $1\,1\,1\,1$, $1\,1\,2$, $2\,2$, $1\,3$ ve $4$ örüntülerini sayar.

| $f$ | sayımlar | kullanılan asal sayısı | en yakın grup |
| --- | --- | --- | --- |
| $x^4 - x - 1$ | 69, 517, 247, 673, 493 | 1999 | $S_4$ |
| $x^4 + 8x + 12$ | 167, 0, 497, 1334, 0 | 1998 | $A_4$ |
| $x^4 + 1$ | 486, 0, 1513, 0, 0 | 1999 | $V_4$ |
| $x^4 - 4x^2 + 2$ | 500, 0, 494, 0, 1005 | 1999 | $C_4$ |
| $x^4 - 2$ | 236, 508, 755, 0, 500 | 1999 | $D_4$ |

Toplam 24'e ölçeklenen devir tipi payları şöyledir. $S_4$ için 1, 6, 3, 8, 6; $A_4$ için 2, 0, 6, 16, 0. $D_4$ için 3, 6, 9, 0, 6; $C_4$ için 6, 0, 6, 0, 12; $V_4$ için 6, 0, 18, 0, 0. $x^4 - 2$ için sayılan paylar 0.118, 0.254, 0.378, 0 ve 0.250'dir. Bunlar $D_4$'ün 0.125, 0.25, 0.375, 0 ve 0.25 paylarına yakındır. Her satırda en yakın grup, `Group` fonksiyonunun döndürdüğü gruptur. Sıfırlar tek başına grupların çoğunu eler. $x^4 + 8x + 12$ için $1\,1\,2$ ve $4$ örüntülerindeki sıfırlar yalnızca $A_4$ ve $V_4$'ü bırakır, çok sayıdaki 3-devir ise $V_4$'ü dışarıda bırakır.
:::

::: solution exr:cgal-lean-cubic-disc
`Cubic.discr` tanımı, @prop:cgal-cubic-formula önermesindeki formülün dört alan cinsinden yazılışıdır. Tanımı açınca geriye aritmetik kalır ve bunu `norm_num` yapar.

```lean
example : (⟨1, 0, -3, 1⟩ : Cubic ℚ).discr = 81 := by
  norm_num [Cubic.discr]
```

Mathlib ayrıca `Cubic.discr` değerinin, kök farklarının karelerinin çarpımına eşit olduğunu `Cubic.discr_eq_prod_three_roots` içinde ispatlar. @def:cgal-discriminant ile bağlantı budur.
:::

::: solution exr:cgal-biquadratic
Burada $a = c = 0$, bu yüzden formül $R = x^3 - bx^2 - 4dx + 4bd = (x - b)(x^2 - 4d)$ verir. $f'(\alpha) = 4\alpha^3 + 2b\alpha$ olmak üzere @prop:cgal-cubic-formula gereğince $f'(\alpha_i)$ çarpımı, $16d$ çarpı $\prod(2\alpha_i^2 + b)$'dir. $2\alpha^2 + b$ sayıları her biri iki kez olmak üzere $\pm\sqrt{b^2 - 4d}$'dir, bu yüzden bu çarpım $(b^2 - 4d)^2$'dir ve $\Delta = 16d(b^2 - 4d)^2$.

$d$ bir kareyse $R$'nin $\mathbb{Q}$'da üç kökü vardır, bu yüzden $G = V_4$. Aksi hâlde $R$'nin tek kökü $t = b$'dir ve $t^2 - 4d = b^2 - 4d$, $a^2 - 4(b - t) = 0$. Şimdi $b^2 - 4d$ bir kare değildir, çünkü aksi hâlde $f$, $x^2$ cinsinden iki ikinci dereceden polinomun çarpımı olarak çarpanlarına ayrılırdı. Ayrıca $f$'nin kökleri farklı olduğu için $b^2 - 4d$, 0 değildir. Bu yüzden $b^2 - 4d$, ancak ve ancak $(b^2 - 4d)\Delta = 16d(b^2 - 4d)^3$ bir kare ise, yani $d(b^2 - 4d)$ bir kare ise iyidir. O zaman @prop:cgal-c4-d4 gereğince $G = C_4$, aksi hâlde $G = D_4$ olur.
:::

::: solution exr:cgal-trinomial
Bir $\alpha$ kökü için $\alpha f'(\alpha) = n\alpha^n + a\alpha = n(-a\alpha - b) + a\alpha = -(n - 1)a\alpha - nb$. Önce $ab \neq 0$ olsun ve $c = (n - 1)a$ alalım. Bu durumda şu bulunur:
$$ \prod_i \alpha_if'(\alpha_i) = \prod_i(-c\alpha_i - nb) = c^n\prod_i\Big(-\frac{nb}{c} - \alpha_i\Big) = c^nf\Big(-\frac{nb}{c}\Big) . $$
Çarpımı açınca $c^nf(-nb/c) = (-1)^nn^nb^n - nbac^{n-1} + bc^n = (-1)^nn^nb^n - b(n - 1)^{n-1}a^n$ bulunur. Ayrıca $\prod\alpha_i = (-1)^nb$. Bölünce şu elde edilir:
$$ \prod_i f'(\alpha_i) = n^nb^{n-1} + (-1)^{n-1}(n - 1)^{n-1}a^n , $$
ve @prop:cgal-cubic-formula formülü verir. İki taraf da $a$ ve $b$ cinsinden polinomlardır ve $ab \neq 0$ olduğunda eşittirler, bu yüzden her yerde eşittirler.

$n = 2$ için formül $-(4b - a^2) = a^2 - 4b$ verir. $n = 3$ için $-(27b^2 + 4a^3)$ verir; bu, $p = a$, $q = b$ ile $-4p^3 - 27q^2$ formülüdür.
:::

::: solution exr:cgal-sn-every-n
1. Baş katsayı $-15 + 10 + 6 = 1$'dir. 2 modülünde $-15 \equiv 1$ ve $10 \equiv 6 \equiv 0$, bu yüzden $f \equiv f_2$. Aynı şekilde $f \equiv f_3 \pmod 3$ ve $f \equiv f_5 \pmod 5$. Her $\mathbb{F}_p$ üzerinde her dereceden indirgenemez polinomlar vardır (@thm:ffld-factor-xq), bu yüzden $f_2, f_3, f_5$ vardır. $f_5$ için $n - 2$'yi tek sayı olan bir parça olarak ya da $1 + (n - 3)$ olarak yazın ve farklı çarpanlar seçin.
2. $f_2, f_3, f_5$'in her birinin kendi asalı modülünde farklı indirgenemez çarpanları vardır, bu yüzden orada farklı kökleri vardır ve $p = 2, 3, 5$ için $p \nmid \Delta(f)$. 2 modülünde örüntü $n$'dir, bu yüzden $f$ indirgenemezdir ve $G$ bir $n$-devir içerir. Yani $G$ geçişlidir. 3 modülünde örüntü $1\,(n - 1)$'dir ve bu bir $(n - 1)$-devir verir. 5 modülünde örüntü $2$ ile tek sayı olan parçalardan oluşur; bu da bir 2-devri ve uzunlukları tek sayı olan devirleri bulunan bir $\sigma$ verir. $m$, tek sayı olan parçaların en küçük ortak katıysa $\sigma^m$ bir transpozisyondur.
3. $(n - 1)$-devir bir $i$ noktasını sabit bırakır ve diğerlerini tek devirde hareket ettirir. Bu yüzden $i$'nin sabitleyeni diğer noktalarda geçişlidir ve $G$'nin geçişliliğiyle birlikte $G$, farklı noktaların sıralı ikililerinde geçişli olur. $(jk)$ transpozisyonunu, $j, k$'yi herhangi $j', k'$ noktalarına gönderen bir elemanla eşleyince $(j'k')$ bulunur. Yani $G$ her transpozisyonu içerir ve @prop:alt-transpositions-generate gereğince $G = S_n$.
:::

::: solution exr:cgal-q8
1. $N$, $K$'den $\mathbb{Q}(\sqrt 3)$'e norm olsun; yani bir elemanın ve onun $s$ altındaki görüntüsünün çarpımı. O zaman $N(u) = (2 + \sqrt 2)(2 - \sqrt 2)(3 + \sqrt 3)^2 = 2(3 + \sqrt 3)^2$. $u = w^2$ ve $w \in K$ olsaydı $N(u) = N(w)^2$, $\mathbb{Q}(\sqrt 3)$'te bir kare olurdu. O zaman 2, $\mathbb{Q}(\sqrt 3)$'te bir kare olurdu ve bu yanlıştır. Bu yüzden $x^2 - u$, $K$ üzerinde indirgenemezdir ve $[L : \mathbb{Q}] = 8$.
2. $t$, $\sqrt 3$'ün işaretini değiştirsin. O zaman $u\,s(u) = 2(3 + \sqrt 3)^2$, $u\,t(u) = 6(2 + \sqrt 2)^2$ ve $u\,st(u) = 12$. Bu yüzden şunlar bulunur:
$$ s(u) = \Big(\frac{\sqrt 2(3 + \sqrt 3)}{a}\Big)^2, \quad t(u) = \Big(\frac{\sqrt 6(2 + \sqrt 2)}{a}\Big)^2, \quad st(u) = \Big(\frac{2\sqrt 3}{a}\Big)^2 . $$
$a$'nın $\mathbb{Q}$ üzerindeki minimal polinomunun kökleri $\pm\sqrt{u}$ ve $u$'nun eşleniklerinin karekökleridir. Hepsi $L$'dedir ve derece nedeniyle $K \subseteq \mathbb{Q}(a)$ olduğundan $L = \mathbb{Q}(a)$. Bu yüzden $L$ bir parçalanma cismidir ve $L/\mathbb{Q}$ bir Galois genişlemesidir.
3. $K$ üzerinde $s$'ye kısıtlanan bir $\rho$ elemanı $a$'yı $s(u)$'nun bir karekökü olan bir elemana gönderir, bu yüzden $\varepsilon = \pm 1$ için $\rho(a) = \varepsilon\sqrt 2(3 + \sqrt 3)/a$ olur. O zaman şu bulunur:
$$ \rho^2(a) = \frac{\varepsilon\rho(\sqrt 2)(3 + \sqrt 3)}{\rho(a)} = \frac{-\varepsilon\sqrt 2(3 + \sqrt 3)\,a}{\varepsilon\sqrt 2(3 + \sqrt 3)} = -a . $$
Aynı hesap $t$ ve $st$ için de geçerlidir, çünkü $t$ ve $st$ formüllerdeki $\sqrt 6$ ve $\sqrt 3$'ün işaretini değiştirir. Bu yüzden $K$'yi hareket ettiren altı elemanın hepsinin karesi, $K$'yi sabit bırakan $z\colon a \mapsto -a$ dönüşümüdür. Grubun mertebesi 8'dir ve mertebesi 2 olan tek elemanı $z$'dir. Mertebesi 4 olan altı elemanı vardır ve mertebesi 8 olan elemanı yoktur, bu yüzden devirli değildir. Mertebesi 2 olan tek bir elemanı bulunan, mertebesi 8 olan gruplar $C_8$ ve $Q_8$'dir, bu yüzden grup $Q_8$'dir.
:::

::: solution exr:cgal-stickelberger
$p \nmid \Delta(f)$ olduğundan $\bar f$ indirgemesinin, $\mathbb{F}_p$ üzerindeki bir $\bar L$ parçalanma cisminde farklı kökleri vardır. $\operatorname{Gal}(\bar L/\mathbb{F}_p)$ grubu $x \mapsto x^p$ ile üretilir (@thm:ffld-galois-cyclic). Bu dönüşüm, $k$ dereceli her indirgenemez çarpanın köklerini tek bir $k$-devirde permüte eder, bu yüzden işareti $(-1)^{n-r}$'dir. @thm:cgal-discriminant-square teoreminin ispatı, $\bar\delta \neq -\bar\delta$ olduğundan, bir elemanın ancak ve ancak çift permütasyon ise $\bar\delta$'yı sabit bıraktığını gösterir. Bu yüzden $\Delta(f) \bmod p = \bar\delta^2$, ancak ve ancak $\bar\delta \in \mathbb{F}_p$ ise, yani ancak ve ancak $n - r$ çift ise $\mathbb{F}_p$'de bir karedir.

$x^3 - 2$ için $\Delta = -108$. 5 modülünde $-108 \equiv 2$ bir kare değildir ve $x^3 - 2 = (x + 2)(x^2 - 2x - 1)$ için $r = 2$, yani $n - r = 1$ tek sayıdır. 7 modülünde $-108 \equiv 4 = 2^2$ ve $x^3 - 2$ indirgenemezdir, bu yüzden $r = 1$ ve $n - r = 2$ çifttir.
:::

::: solution exr:cgal-frobenius-divisions
1. $\tau = g\sigma g^{-1}$ ise $\langle\tau\rangle = g\langle\sigma\rangle g^{-1}$, bu yüzden eşlenik elemanlar aynı bölüğün içindedir. Yani bir bölük, eşlenik sınıflarının birleşimidir. $\langle\sigma\rangle = g\langle\tau\rangle g^{-1}$ ise $\sigma = g\tau^kg^{-1}$ olur ve $k$, $\tau$'nun mertebesiyle aralarında asaldır. $\tau$'nun her devrinin $\ell$ uzunluğu bu mertebeyi böler, bu yüzden $\tau^k$ aynı noktaları $\ell$ uzunluklu devirlerde hareket ettirir. Bu yüzden $\tau^k$ ve $\sigma$, $\tau$'nun devir tipine sahiptir.
2. $S_n$'de aynı devir tipine sahip iki permütasyon eşleniktir (@thm:alt-conjugacy). 1. madde gereğince $\sigma$, $\tau$'nun devir tipine sahiptir, bu yüzden $\sigma$ ve $\tau$ eşleniktir.
3. $C_5 = \langle\sigma\rangle$ grubu değişmelidir, bu yüzden her eleman için bir tane olmak üzere beş sınıfı vardır. Bölükleri $\{1\}$ ve $\{\sigma, \sigma^2, \sigma^3, \sigma^4\}$'tür, çünkü dördü de aynı alt grubu üretir. Frobenius'un teoremi $1/5$ ve $4/5$ yoğunluklarını verir, yani $1^5$ ve $5$ örüntülerinin paylarını verir. Chebotarev'un teoremi her $\sigma^k$'ye ayrı ayrı $1/5$ yoğunluğunu verir, bu yüzden ikinci bölüğün dört sınıfını birbirinden ayırır.
:::

::: solution exr:cgal-hilbert-x5-x-t
1. 2 modülünde $x^5 - x - 1 = (x^2 + x + 1)(x^3 + x^2 + 1)$ olur ve iki çarpan da indirgenemezdir, çünkü hiçbirinin $\mathbb{F}_2$'de kökü yoktur. 3 modülünde indirgenemezdir. 2 ve 3'ün hiçbiri $2869$'u bölmez. Bu yüzden $f_1$, $\mathbb{Q}$ üzerinde indirgenemezdir ve @thm:cgal-dedekind gereğince $G$ bir 5-devir ve $2\,3$ tipinde bir $\sigma$ elemanı içerir. O zaman $\sigma^3$ bir transpozisyondur. Bir 5-devir ve bir transpozisyon, @ex:cgal-quintic-s5 örneğindeki gibi $S_5$'i üretir. Bu yüzden $G = S_5$.
2. $f_0 = x(x^4 - 1)$ ve $f_{30}(2) = 32 - 2 - 30 = 0$, bu yüzden $f_{30} = (x - 2)(x^4 + 2x^3 + 4x^2 + 8x + 15)$. İkisi de indirgenebilirdir, bu yüzden grupları geçişli değildir ve $S_5$ değildir.
:::
