---
title: Çözümler
source: content/A5-galois-theory/12-infinite-galois/solutions.md
source_hash: "fa15f393"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:igal-closure-fp
1. $\mathbb{F}_{p^4}$ ve $\mathbb{F}_{p^6}$ cisimleri $\mathbb{F}_{p^{12}}$ içinde yer alır, çünkü 4 ve 6, 12'yi böler. $\mathbb{F}_{p^9}$ yer almaz, çünkü $9 \nmid 12$. $\mathbb{F}_{p^4}$ ve $\mathbb{F}_{p^6}$ cisimlerini içeren en küçük cisim $\mathbb{F}_{p^{12}}$'dir, çünkü $\operatorname{lcm}(4, 6) = 12$.
2. $20 = 4 \cdot 5$ ve $e_{20} = 16$, çünkü $16 \equiv 0 \pmod 4$ ve $16 \equiv 1 \pmod 5$. $24 = 8 \cdot 3$ ve $e_{24} = 16$, çünkü $16 \equiv 0 \pmod 8$ ve $16 \equiv 1 \pmod 3$. İkisi de $16 \bmod 4 = 0 = e_4$ değerine indirgenir.
3. $\operatorname{Fr}^{-1}$'in ailesi $-1$ tam sayısının ailesidir, yani $a_n = n - 1$. $n = 1, \dots, 6$ için bu aile $0, 1, 2, 3, 4, 5$ olur.
:::

::: answer chk:igal-limits
1. $-1 = (2, 8, 26)$, çünkü $-1 \equiv 3^k - 1 \pmod{3^k}$.
2. 2 ve 4 modülünde $5 \cdot 1 \equiv 1$, $5 \cdot 5 = 25 \equiv 1 \pmod 8$ ve $5 \cdot 13 = 65 \equiv 1 \pmod{16}$. Böylece $1/5 = (1, 1, 5, 13, \dots)$.
3. Her çarpanda 6 tam sayısı: $(6, 6, 6, \dots)$. $\mathbb{Z}_2$ içinde bu $(0, 2, 6, 6, \dots)$ dizisi, $\mathbb{Z}_3$ içinde $(0, 6, 6, \dots)$ dizisi, $\mathbb{Z}_5$ içinde $(1, 6, 6, \dots)$ dizisidir.
:::

::: answer chk:igal-krull
1. $a_6 = 1$ olan $a$ elemanları, yani $\mathbb{F}_{p^6}$ üzerinde $\operatorname{Fr}$ ile örtüşen otomorfizmalar. Uyumluluk gereğince $a_2 = 1$ ve $a_3 = 1$ olur, dolayısıyla 2, 3 ve 6. düzeylerde aile $1, 1, 1$'dir.
2. Açık değildir: açık bir alt grubun indeksi @prop:igal-closed-open gereğince sonludur ve $\widehat{\mathbb{Z}}$ sonsuzdur. Kapalıdır: kapanışındaki bir eleman her $n$ düzeyinde 0'dır, dolayısıyla 0'dır.
3. $\operatorname{Fr}$'nin görüntüsü, mertebesi $n$ olan $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p)$ grubunu üretir, dolayısıyla kısıtlama örtendir. Çekirdeğe göre bölüm grubu, mertebesi $n$ olan bu gruptur.
:::

::: answer chk:igal-fundamental
1. $6\widehat{\mathbb{Z}}$, yani $a_6 = 0$ olan aileler. İndeksi, madde 3 gereğince $[\mathbb{F}_{p^6} : \mathbb{F}_p] = 6$'dır.
2. İkisi için de evet. $\widehat{\mathbb{Z}}$ grubu değişmelidir, dolayısıyla her alt grup normaldir ve madde 4 uygulanır. $\mathbb{F}_p$ üzerinde grup $\mathbb{Z}_2$'dir. $\mathbb{F}_{p^2}$ üzerinde grup $2\mathbb{Z}_2$'dir ve yine $\mathbb{Z}_2$'ye izomorftur.
3. Madde 1: $H$'nin sabit cisminin grubu $\overline{H}$'dir. $\langle\operatorname{Fr}\rangle$'nin kapanışı $\widehat{\mathbb{Z}}$'dir, dolayısıyla ikisi de $\widehat{\mathbb{Z}}$'nin sabit cismini, yani $\mathbb{F}_p$'yi sabit bırakır.
:::

::: answer chk:igal-cyclotomic
1. Karmaşık eşlenik alma $\zeta$'yı $\zeta^{-1}$'e gönderir, dolayısıyla bu $-1 \in \mathbb{Z}_5^\times$ elemanıdır. $5^3$ düzeyine kadar $(4, 24, 124)$ olur.
2. 9 modülünde 2'nin kuvvetleri $2, 4, 8, 7, 5, 1$'dir, dolayısıyla mertebe 6'dır. 27 modülünde mertebe $18 = 2 \cdot 3^2$'dir, @sec:igal-cyclotomic kısmındaki gibi.
3. $\varphi(81)/2 = 54/2 = 27$.
:::

::: answer chk:igal-square-roots
1. Dizi $\sqrt 2$ ve $\sqrt 3$'ün işaretini değiştirir. $\sqrt 6$'yı sabit bırakır, çünkü $(-1)(-1) = 1$. $\sqrt{30}$'u da sabit bırakır, çünkü $(-1)(-1)(+1) = 1$. $\sqrt{10}$ ve $\sqrt{15}$'in işaretini değiştirir.
2. @prop:igal-square-roots önermesinin 3. maddesi gereğince ikinci dereceden alt cisimler, $1 < d \mid 2 \cdot 3 \cdot 5 \cdot 7$ koşulunu sağlayan $\mathbb{Q}(\sqrt d)$ cisimleridir. Bunlardan $2^4 - 1 = 15$ tane vardır.
3. $W$ yoğundur, dolayısıyla kapanışı $G$'dir. Ama $W$ sayılabilirdir, $G$ ise değildir, dolayısıyla $W \neq G$.
:::

::: answer chk:igal-absolute
1. $G_{\mathbb{F}_9} \cong \widehat{\mathbb{Z}}$ ve bu grup topolojik olarak $x \mapsto x^9$ ile üretilir.
2. $E = \mathbb{Q}(\sqrt 2, \sqrt 3)$, $\overline{\mathbb{Q}}$ içinde sonlu bir Galois genişlemesidir. @thm:igal-fundamental teoreminin 4. maddesi gereğince $G_{\mathbb{Q}}$'nun $\operatorname{Gal}(\overline{\mathbb{Q}}/E)$ açık normal alt grubuna göre bölüm grubu $\operatorname{Gal}(E/\mathbb{Q})$'dur.
3. $G_{\mathbb{R}}$ sonludur, dolayısıyla her alt grubu açıktır. $\{1\}$ alt grubu $\mathbb{C}$'yi, $G_{\mathbb{R}}$ ise $\mathbb{R}$'yi sabit bırakır.
:::

## Alıştırmalar

::: solution exr:igal-family-values
$14 = 2 \cdot 7$ ve $e_{14} = 8$, çünkü $8 \equiv 0 \pmod 2$ ve $8 \equiv 1 \pmod 7$. $18 = 2 \cdot 9$ ve $e_{18} = 10$. $36 = 4 \cdot 9$ ve $e_{36} = 28$, çünkü $28 = 4 \cdot 7$ ve $28 = 3 \cdot 9 + 1$. Sonra $28 \bmod 18 = 10 = e_{18}$, $28 \bmod 12 = 4 = e_{12}$ ve $28 \bmod 9 = 1 = e_9$.
:::

::: solution exr:igal-three-adic
$-1 = (2, 8, 26, 80)$. $1/2$ için: $2 \cdot 2 = 4$, $2 \cdot 5 = 10$, $2 \cdot 14 = 28$ ve $2 \cdot 41 = 82$ sayıları sırasıyla 3, 9, 27 ve 81 modülünde 1'dir. Böylece $1/2 = (2, 5, 14, 41)$ olur ve düzeyler uyumludur: $41 \equiv 14 \pmod{27}$, $14 \equiv 5 \pmod 9$ ve $5 \equiv 2 \pmod 3$. 3'ün bir tersi $x$ olsaydı $3x_1 \equiv 1 \pmod 3$ sağlanırdı ve bunun çözümü yoktur.
:::

::: solution exr:igal-fixed-fields
$\operatorname{Fr}^6$, $x$'i ancak ve ancak $x^{p^6} = x$ ise sabit bırakır, dolayısıyla sabit cismi $\mathbb{F}_{p^6}$'dır. $\operatorname{Fr}^2 = \operatorname{Fr}^6\operatorname{Fr}^{-4}$ olduğundan ve 2, 4 ile 6'yı böldüğünden ikinci alt grup $\langle\operatorname{Fr}^2\rangle$'dir ve sabit cismi $\mathbb{F}_{p^2}$'dir. @thm:igal-fundamental teoreminin 1. maddesi gereğince kapanışlar bu cisimlerin grupları olan $6\widehat{\mathbb{Z}}$ ve $2\widehat{\mathbb{Z}}$'dir.
:::

::: solution exr:igal-count-3
$\sum_{d \mid n} d\,N_d = 3^n$ eşitliğinden: $N_1 = 3$, $2N_2 = 9 - 3$ olduğundan $N_2 = 3$ ve $3N_3 = 27 - 3$ olduğundan $N_3 = 8$. Son olarak $4N_4 = 81 - 3 - 6 = 72$ olduğundan $N_4 = 18$. $n = 4$ için kontrol: $3 + 2 \cdot 3 + 4 \cdot 18 = 81$.
:::

::: solution exr:igal-sign-vector
$\varepsilon$, $\sqrt d$'yi $\chi_d(\varepsilon)\sqrt d$'ye gönderir. Böylece $\sqrt 6 \mapsto -\sqrt 6$, $\sqrt{10} \mapsto \sqrt{10}$, $\sqrt{15} \mapsto -\sqrt{15}$ ve $\sqrt{30} \mapsto \sqrt{30}$ olur. Dolayısıyla $\varepsilon$, $H_{10}$ ve $H_{30}$ içindedir; $H_6$ ve $H_{15}$ içinde değildir.
:::

::: solution exr:igal-compute
`Compatible(Odd, 1000)` doğru döndürür. $n = 1, \dots, 15$ için `Match` fonksiyonu, $1, \dots, n$ düzeylerinde şunu verir:
$$ k = 0, 0, 4, 4, 16, 16, 316, 736, 1576, 1576, 24256, 24256, 135136, 135136, 135136 , $$
bu değer düzeylerin ekoku modülünde tektir ve ekok en sonunda 360 360 olur. En küçük $k$ ancak ekok değiştiğinde değişebilir: $n = 2, 3, 4, 5, 7, 8, 9, 11, 13$ için. Bunların her birinde değişir, yalnızca $n = 2$ ve $n = 4$ hariç, çünkü orada eski $k$ zaten uygundur.

$n = 1, \dots, 12$ için `CountIrreducible(2, n)` sonucu $2, 1, 2, 3, 6, 9, 18, 30, 56, 99, 186, 335$ değerlerini verir ve `BruteIrreducible`, $n \leq 8$ için aynı sonucu verir. $n = 12$ için: $2 + 2 \cdot 1 + 3 \cdot 2 + 4 \cdot 3 + 6 \cdot 9 + 12 \cdot 335 = 4096 = 2^{12}$.

`FrobOrder`, 4. dereceden indirgenemez olan $x^4 + x + 1$ için 4 verir. $m = x^5 + x^4 + 1$ için 6 verir. Çin kalan teoremi gereğince $\mathbb{F}_2[x]/(m) \cong \mathbb{F}_4 \times \mathbb{F}_8$. Frobenius birinci çarpanda 2, ikincide 3 mertebelidir, dolayısıyla çarpımda mertebesi $\operatorname{lcm}(2, 3) = 6$'dır.
:::

::: solution exr:igal-lean
$L$'yi grubunun sabit cismi olarak yazın, grubu $M$'nin grubuyla değiştirin ve geri yazın.

```lean
import Mathlib.FieldTheory.Galois.Infinite

example {k K : Type*} [Field k] [Field K] [Algebra k K] [IsGalois k K]
    (L M : IntermediateField k K) (h : L.fixingSubgroup = M.fixingSubgroup) : L = M := by
  rw [← InfiniteGalois.fixedField_fixingSubgroup L, h,
    InfiniteGalois.fixedField_fixingSubgroup M]
```

Lemma sonluluk gerektirmez, çünkü Mathlib @prop:igal-extend önermesini her cebirsel genişleme için ispatlar.
:::

::: solution exr:igal-finite-closed
$\sigma \notin H$ olsun. Her $h \in H$ için $h^{-1}\sigma \neq 1$ olduğundan bu eleman $L$ içinde bir $\alpha_h$'yi hareket ettirir. @prop:igal-finite-pieces önermesinin 1. ve 2. maddeleri gereğince bir $E \in \mathcal{E}$, sonlu sayıdaki $\alpha_h$'yi içerir. Bir $h \in H$, $\sigma N_E$ içinde olsaydı $h$ ve $\sigma$, $E$ üzerinde örtüşürdü ve $h^{-1}\sigma$, $\alpha_h$'yi sabit bırakırdı. Dolayısıyla $\sigma N_E$, $H$ ile kesişmez ve $\sigma \notin \overline{H}$.

Aşikâr grup sonludur, dolayısıyla kapalıdır. $\{\sigma\}$ kümesi için $\tau \neq \sigma$ alın. O zaman $\sigma^{-1}\tau$ bir $\alpha$'yı hareket ettirir ve $\alpha \in E$ olacak şekilde $E$ ile $\tau N_E$ kümesi $\sigma$'yı içermez. Böylece $\overline{\{\sigma\}} = \{\sigma\}$.
:::

::: solution exr:igal-orders-two
Mertebeler $2, 6, 18, 54$'tür ve bunlar $\varphi(3^k)$'ye eşittir. Böylece 2, $k \leq 4$ için $(\mathbb{Z}/3^k)^\times$ grubunu üretir. Her $k$ için $2 = (-1)(-2)$ yazın, burada $-2 = 1 - 3$. @exr:igal-units-3 alıştırmasındaki tümevarım, $1 + 3$ yerine $1 - 3$ ile, $-2$'ye $3^{k-1}$ mertebesini verir. İki çarpan birbiriyle değişmelidir ve mertebeleri aralarında asaldır, dolayısıyla 2'nin mertebesi $2 \cdot 3^{k-1} = \varphi(3^k)$'dir. $\tau \in \operatorname{Gal}(\mathbb{Q}(\zeta_{3^\infty})/\mathbb{Q})$ ve $E \in \mathcal{E}$ olsun. O zaman bir $k$ için $E \subseteq \mathbb{Q}(\zeta_{3^k})$ olur ve bir $\sigma_2^m$ kuvveti $\mathbb{Q}(\zeta_{3^k})$ üzerinde $\tau$ ile örtüşür. Böylece $\sigma_2^m \in \tau N_E$ olur ve $\langle\sigma_2\rangle$ yoğundur. Bu, grubun tamamı değildir. Sayılabilirdir, oysa $\mathbb{Z}_3^\times$ sayılamazdır, çünkü $1 + 3\mathbb{Z}_3 \cong \mathbb{Z}_3$ içerir (@exr:igal-units-3).
:::

::: solution exr:igal-sign-subgroup
$H$, $\varepsilon_1\varepsilon_2 = 1$ ve $\varepsilon_1\varepsilon_3 = 1$ olan kümedir, yani $H = H_6 \cap H_{10}$. $\varepsilon_1 = \varepsilon_2 = \varepsilon_3 = 1$ olan dizilerden oluşan $\operatorname{Gal}(L/L_3)$ grubunu içerir, dolayısıyla açıktır. $\operatorname{Gal}(L_3/\mathbb{Q}) \cong (\mathbb{Z}/2)^3$ içindeki görüntüsü $\{(+,+,+), (-,-,-)\}$'dir ve indeksi 4'tür, dolayısıyla $H$'nin indeksi 4'tür. Elemanları $\sqrt 6$ ve $\sqrt{10}$'u sabit bırakır. @prop:igal-square-roots önermesinin 3. maddesi gereğince $\mathbb{Q}(\sqrt 6) \neq \mathbb{Q}(\sqrt{10})$ olduğundan $\mathbb{Q}(\sqrt 6, \sqrt{10})$ cisminin derecesi 4'tür. @thm:igal-fundamental teoreminin 3. maddesi gereğince sabit cismin derecesi 4'tür, dolayısıyla bu cisim $\mathbb{Q}(\sqrt 6, \sqrt{10})$'dur. Bu cisim ayrıca $\sqrt{15} = \sqrt 6\sqrt{10}/2$'yi de içerir.
:::

::: solution exr:igal-three-part
$3 \nmid m$ olmak üzere $n = 3^j m$ yazın. O zaman $f_n \equiv 1 \pmod{3^j}$ ve $f_n \equiv 0 \pmod m$. $n = 1, \dots, 9$ için bu $0, 0, 1, 0, 0, 4, 0, 0, 1$ verir. $\mathbb{F}_{p^n}$ üzerinde $\sigma_f$ dönüşümü $\operatorname{Fr}^{f_n}$'dir ve bu, $d = \gcd(f_n, n) = m$ olmak üzere $\mathbb{F}_{p^d}$'yi sabit bırakır. Dolayısıyla sabit cisim, $3 \nmid m$ olan $\mathbb{F}_{p^m}$ cisimlerinin birleşimidir. @thm:igal-fundamental teoreminin 1. maddesi gereğince $\langle\sigma_f\rangle$'nin kapanışı bu cismin grubudur. $\prod_\ell \mathbb{Z}_\ell$ içinde bu, $\ell = 3$ çarpanında $\mathbb{Z}_3$, diğer her çarpanda 0'dır.
:::

::: solution exr:igal-factorial-limit
$k \geq n$ için $n$, $k!$'i böler, dolayısıyla $\operatorname{Fr}^{k!}$, $\mathbb{F}_{p^n}$ üzerinde birim dönüşümdür. Birim elemanı içeren bir açık $U$ kümesi bir $N_{\mathbb{F}_{p^n}}$ kümesini içerir. O zaman tüm $k \geq n$ için $\operatorname{Fr}^{k!} \in U$ olur. $\widehat{\mathbb{Z}}$ içinde bu, $k \geq n$ olduğunda $k! \in n\widehat{\mathbb{Z}}$ demektir: her düzeyde $k!$ sonunda 0 olur. Aynı şekilde $k \geq n$ için $k! - 1 \equiv -1 \pmod n$ olur, dolayısıyla $\operatorname{Fr}^{k! - 1}$, $\operatorname{Fr}^{-1}$'e yakınsar.
:::

::: solution exr:igal-chain
$L$'nin elemanlarını $\alpha_1, \alpha_2, \dots$ olarak listeleyin ve $E_n$, @prop:igal-extend ispatındaki gibi $m_{\alpha_1}\cdots m_{\alpha_n}$ polinomunun köklerinin $K$ üzerinde ürettiği cisim olsun. $L/K$ normal olduğundan bu kökler $L$ içindedir ve her $E_n$, ayrılabilir bir polinomun parçalanma cismidir. Dolayısıyla $E_n$ sonlu Galois'dır ve birleşim $L$'dir.

Her $E \in \mathcal{E}$ sonlu sayıda elemanla üretilir, dolayısıyla bir $E_n$ içinde yer alır. Zincir üzerinde uyumlu bir $(\sigma_n)$ ailesi verildiğinde, $E \subseteq E_n$ olan herhangi bir $n$ için $\sigma_E = \sigma_n|_E$ alın. Bu, uyumluluk gereği $n$'ye bağlı değildir. Böylece $\mathcal{E}$'den zincire kısıtlama, uyumlu aileler arasında birebir ve örten bir dönüşümdür ve @thm:igal-galois-limit izomorfizmayı verir. $\overline{\mathbb{F}}_p$ için @sec:igal-closure-fp kısmındaki $K_n = \mathbb{F}_{p^{n!}}$ zinciri işe yarar. $\mathbb{Q}^{\mathrm{ab}}$ için $E_n = \mathbb{Q}(\zeta_{n!})$ alın.
:::

::: solution exr:igal-finite-index
$a = nb$ ise $\mathbb{Z}/n$ içinde $a_n = n b_n = 0$ olur. Tersine $a_n = 0$ olsun. Her $m$ için $a_{mn} \equiv a_n = 0 \pmod n$ olduğundan $a_{mn} = nc$ yazılır ve $c$, $m$ modülünde belirlidir. $b_m = c$ alın. $m' \mid m$ ise $nb_m \equiv nb_{m'} \pmod{m'n}$ olur, dolayısıyla $b_m \equiv b_{m'} \pmod{m'}$. Ayrıca $a_m \equiv a_{mn} = nb_m \pmod m$. Böylece $b$ uyumludur ve $a = nb$.

$H$'nin indeksi $n$ olsun. $\widehat{\mathbb{Z}}/H$ bölüm grubunun mertebesi $n$'dir, dolayısıyla her $x$ için $nx \in H$ olur ve $n\widehat{\mathbb{Z}} \subseteq H$. $n\widehat{\mathbb{Z}} = N_{\mathbb{F}_{p^n}}$ açık olduğundan, @prop:igal-closed-open gereğince $H$ açıktır. $(\mathbb{Z}/2)^{\mathbb{N}}$ içinde her elemanda $2x = 0$ olur, dolayısıyla bu argüman bir şey vermez ve @prop:igal-index-two, indeksi 2 olan ama açık olmayan alt gruplar bulur.
:::

::: solution exr:igal-units-2
$k \geq 3$ için $5^{2^{k-3}} \equiv 1 + 2^{k-1} \pmod{2^k}$ olduğunu gösteririz. $k = 3$ için bu $5 \equiv 5 \pmod 8$ olur. $5^{2^{k-3}} = 1 + 2^{k-1} + t2^k$ ise karesini almak $1 + 2^k$ artı $2^{k+1}$'in katlarını verir, çünkü $2(k - 1) \geq k + 1$. Böylece 5'in $2^k$ modülündeki mertebesi $2^{k-2}$'yi böler ve $2^{k-3}$'ü bölmez. Mertebe $2^{k-2}$'dir.

5'in kuvvetleri 4 modülünde 1'dir, $-1$ ise değildir. Dolayısıyla $\{\pm 1\} \cap \langle 5\rangle = \{1\}$ olur ve $\{\pm 1\} \times \langle 5\rangle$ çarpımının $2^{k-1} = \lvert(\mathbb{Z}/2^k)^\times\rvert$ elemanı vardır. Ayrıca $\langle 5\rangle$, 4 modülünde 1 olan $2^{k-2}$ sınıfın kümesidir. $a \mapsto 5^a$ ile verilen $\mathbb{Z}/2^{k-2} \to (1 + 4\mathbb{Z})/2^k$ dönüşümleri izomorfizmadır ve indirgemeyle uyumludur. Limitte $\mathbb{Z}_2 \cong 1 + 4\mathbb{Z}_2$ elde edilir. $\mathbb{Z}_2$'nin her tersinir elemanı, $\pm 1$ ile $1 + 4\mathbb{Z}_2$'nin tek bir elemanının çarpımıdır, dolayısıyla $\mathbb{Z}_2^\times \cong \{\pm 1\} \times \mathbb{Z}_2$.
:::

::: solution exr:igal-units-3
$u \equiv 1 \pmod 3$ olmak üzere $4^{3^{k-1}} = 1 + 3^k u$ olduğunu gösteririz. $k = 1$ için $4 = 1 + 3$. $1 + 3^k u$ ifadesinin küpü $1 + 3^{k+1}u + 3^{2k+1}u^2 + 3^{3k}u^3$ verir ve son iki terim $3^{k+2}$'nin katlarıdır. Böylece 4'ün $3^k$ modülündeki mertebesi $3^{k-1}$'dir. 3 modülünde 1 olan sınıfların sayısı $3^{k-1}$'dir, dolayısıyla bunlar 4'ün kuvvetleridir. $a \mapsto 4^a$ ile verilen $\mathbb{Z}/3^{k-1} \to (1 + 3\mathbb{Z})/3^k$ dönüşümleri uyumlu izomorfizmalardır ve limit $\mathbb{Z}_3 \cong 1 + 3\mathbb{Z}_3$'tür.

$3^k\mathbb{Z}_3$ alt grupları $\mathbb{Z}_3 \to \mathbb{Z}/3^k$ dönüşümünün çekirdekleridir, dolayısıyla açıktır ve bu yüzden kapalıdır. $\{0\}$ alt grubu @exr:igal-finite-closed gereğince kapalıdır. $H \neq \{0\}$ kapalı olsun. $x \in 3^v\mathbb{Z}_3$ ve $x \notin 3^{v+1}\mathbb{Z}_3$ olacak şekilde en küçük $v$ ile bir $x \in H$ seçin. O zaman $x = 3^v u$ olur, $u$ tersinir bir elemandır. $y \in \mathbb{Z}_3$ ve her $k$ düzeyi için, $m \equiv y \pmod{3^k}$ olan bir tam sayı $mx \equiv yx \pmod{3^k}$ verir. Böylece $yx \in \overline{H} = H$ olur ve $H \supseteq x\mathbb{Z}_3 = 3^v\mathbb{Z}_3$. $v$'nin seçimi gereğince $H \subseteq 3^v\mathbb{Z}_3$.
:::

::: solution exr:igal-two-power-field
$F$'nin bir $F'$ alt cismi, içerdiği $\mathbb{F}_{p^{2^j}}$ cisimlerinin birleşimidir, çünkü her $x \in F'$ bir $\mathbb{F}_{p^{2^j}}$ üretir. Bu $j$ değerleri $0, 1, 2, \dots$ dizisinin bir başlangıç dilimidir. Bu dilim bütün $j$'leri içeriyorsa $F' = F$ olur. Değilse bir $J$'de durur ve $F' = \mathbb{F}_{p^{2^J}}$ olur.

3\. dereceden bir eleman $\mathbb{F}_{p^3}$'ü üretirdi ve bu cisim bir $\mathbb{F}_{p^{2^j}}$ içinde ancak $3 \mid 2^j$ ise yer alır. $p \equiv 1 \pmod 3$ için devirli $\mathbb{F}_p^\times$ grubunun mertebesi 3'e bölünür, dolayısıyla üzerinde küp alma örten değildir. Küp olmayan bir $a$ alın. O zaman $x^3 - a$ polinomunun $\mathbb{F}_p$ içinde kökü yoktur, dolayısıyla indirgenemezdir. Kökleri 3. derecedendir ve hiçbiri $F$ içinde değildir.
:::

::: solution exr:igal-krull1928
Krull'un birim elemanın komşulukları dediği kümeler, $E/K$ sonlu olmak üzere $\operatorname{Gal}(L/E)$ gruplarıdır. Bunlar, bizim $E \in \mathcal{E}$ için $N_E$ kümelerimizle aynı topolojiyi verir, çünkü her sonlu $E$ sonlu bir Galois genişlemesi içinde yer alır ve $E \subseteq E'$ ise $\operatorname{Gal}(L/E)$ grubu $N_{E'}$ grubunu içerir. Krull, ara cisimlerin kapalı alt gruplara karşılık geldiğini ispatlar, @thm:igal-fundamental teoremindeki gibi.

Bizim ispatımız $L$'nin elemanlarını yalnızca bir kez, @prop:igal-extend içinde, sonlu bir parçanın otomorfizmasını $L$'nin tamamına genişletmek için listeler. Diğer her adım her seferinde sonlu sayıda sonlu parçayla çalışır. Sayılamaz bir $L$ için genişletme, sonlu ötesi bir akıl yürütme gerektirir: Steinitz'in cebirsel kapanış kurulumundaki gibi $L$'nin bir iyi sıralaması [@steinitz1910] ya da @thm:aclo-uniqueness ispatındaki gibi Zorn lemması (@thm:fld-zorn).
:::

::: solution exr:igal-steinitz
Bir $F$ alt cismi için $S$, $\mathbb{F}_{p^n} \subseteq F$ olan $n$ sayılarının kümesi olsun. Bölenler altında kapalıdır ve $\mathbb{F}_{p^m}\mathbb{F}_{p^n} = \mathbb{F}_{p^{\operatorname{lcm}(m,n)}}$ olduğundan ekok altında da kapalıdır. $k_\ell$, $\ell^k \in S$ olan en büyük $k$ olsun; böyle bir en büyük $k$ yoksa $k_\ell = \infty$ olsun. O zaman $n \in S$ bağıntısı ancak ve ancak $n$'yi tam bölen her asal kuvvet $S$ içindeyse sağlanır, dolayısıyla $S$, $\ell$-üsleri en çok $k_\ell$ olan $n$ sayılarının kümesidir. $F$, içerdiği $\mathbb{F}_{p^n}$ cisimlerinin birleşimi olduğundan $F$, Steinitz sayısı $\prod_\ell \ell^{k_\ell}$ ile belirlenir. Tersine, herhangi bir Steinitz sayısı için bu $n$'lerle verilen $\mathbb{F}_{p^n}$ cisimlerinin birleşimi bir cisimdir, çünkü bu $n$'lerin kümesi ekok altında kapalıdır. Cisimlerin içerilmesi, üsler üzerindeki sıralamadır.

$2^\infty \cdot 3$ için grup $\{0\} \times 3\mathbb{Z}_3 \times \prod_{\ell \geq 5}\mathbb{Z}_\ell$ grubudur: bir eleman cismi ancak ve ancak her $2^j$ modülünde ve 3 modülünde 0 ise sabit bırakır. Her $k_\ell \in \{0, \infty\}$ olan Steinitz sayıları asal kümeleriyle eşleşir ve @thm:cantor-power-set gereğince bunlardan sayılamaz çoklukta vardır.
:::
